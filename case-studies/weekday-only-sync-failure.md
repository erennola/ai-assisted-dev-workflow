---
title: "Case study: the sync that only failed on weekdays"
summary: "Course completions silently stopped syncing during office hours after a MySQL upgrade. Root cause: a manager report that computed everything, ran for hours and held locks on the table the sync writes to. Fix: server-side pagination."
updated: 2026-12-17
type: case-study
---

# Case study: the sync that only failed on weekdays

> Anonymized from a real production incident on a multi-tenant learning platform (PHP, MySQL 8 on AWS RDS). Table and module names are generic, numbers are rounded, and nothing identifies the client.

## Symptom

Learners finished online courses and the course record correctly showed *complete*. But for some of them the platform's progress tracking never updated, so certificates weren't issued and manager dashboards were wrong. No errors appeared in any log.

Over about two weeks, more than 150 learners and almost 600 course enrollments were affected.

## The pattern that didn't make sense

The first step was not a fix. It was getting the shape of the failure out of the data. The agent wrote a batch of read-only queries (failure rate by day, by hour, by course, by completion duration). I ran them on production and pasted the results back.

| | Failure rate |
|---|---|
| Weekdays | 12–20% |
| Saturday and Sunday | **0%** |
| 17:00 on the worst day | **86%** |

It wasn't about volume either. The busiest day of the period had zero failures. Course length made no difference, and the same learner could have one completion sync and the next one fail.

So something that only happens during office hours was getting in the way of a write.

## Ruling things out

- **What changed?** The database had recently been upgraded from MySQL 5.6 to 8.0.
- **Missing foreign keys?** Some were missing after the upgrade. Restoring them changed nothing, so that wasn't it.

A theory that fit the data: some contention that only office-hours activity triggers. But that was still only a theory.

## Reproduction

The proof came by accident. During a business-hours peak, while testing a backfill for a single affected learner (four rows), the insert failed:

```
Error 1205: Lock wait timeout exceeded; try restarting transaction
```

That's what the sync was hitting, and it failed silently.

`SHOW PROCESSLIST` at the same moment showed five copies of the same report query, **running for 1 to almost 7 hours each**. They came from the manager dashboard's progress report. The query is an `INSERT … SELECT` into a temporary table, so it holds locks while it runs. Managers open that report during their working day. Nobody opens it at night or on weekends.

## Root cause

The report computed progress for every section and every learner in scope, and the frontend paginated the result. After the upgrade, that same query became dramatically slower, and while it ran it blocked the sync's writes. The report's code hadn't changed. I never fully pinned down why MySQL 8 made it so much slower; the fix didn't depend on knowing that.

## Fix

Move pagination to the server: first fetch only the IDs for the requested page, then compute progress just for those.

- Applied to the four endpoints behind the report page.
- On the largest groups it went from 4+ hours to about 50 seconds per page.
- The lock-related failures stopped. Months later, error monitoring still showed zero lock timeouts.
- The affected learners' tracking was backfilled afterwards.

## What the workflow contributed

- **Data before theories.** The hourly and daily breakdown, written by the agent and run by me, turned "it's intermittent" into a precise signature. That signature pointed at human office-hours activity rather than load.
- **The agent never touched production.** Every diagnostic and the backfill went through review. The lock timeout surfaced *because* the backfill ran as a small test first rather than in bulk.
- **Verify the fix against data.** Restoring the foreign keys looked like a fix and changed nothing. The incident was closed only when the failure numbers went to zero.
- **One investigation doc from the first hour.** It had a timeline, hypotheses and their status, queries, and affected-user counts, with a "quick start" section at the top, so any session (or teammate) could pick it up without reading chat history.
- **Reusable lesson recorded.** "A report that computes everything and paginates in the frontend can hold locks for hours: limit first, compute after" went into the project memory.
