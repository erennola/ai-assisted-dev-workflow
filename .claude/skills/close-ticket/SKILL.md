---
name: close-ticket
description: Close out a finished ticket with an incident write-up, an index line and, only if it earned one, a new rule in CLAUDE.md. Use when a fix is merged or a diagnosis is delivered.
---

# Close a ticket

1. **Check that it is finished.** You need the PR link or the delivered diagnosis, and the before-and-after numbers. If the numbers are missing, give me the verification queries and wait for the results.
2. **Write the incident doc** from `templates/incident.md`, in `kb/incidents/<product>/<ticket>-<client>-<topic>.md`. Use IDs or initials for people. No emails, hostnames or credentials.
3. **Add one line** to that folder's `INDEX.md`.
4. **Ask whether it taught us something reusable.** If the same trap could catch someone on a different ticket, propose one bullet for *Known traps* in `CLAUDE.md` and wait for my OK. Most tickets don't need one.
5. **Draft the tracker comment** in chat: the finding, the fix, the PR link. Neutral about status, tagging only people I named. Do not post it.

Do not change the ticket's status, assignee or priority.
