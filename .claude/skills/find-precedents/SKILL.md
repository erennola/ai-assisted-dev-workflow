---
name: find-precedents
description: Search the ticket history and the incident write-ups for the same symptom before a diagnosis is given to anyone. Use at the start of every bug ticket, and again before posting a root cause.
---

# Find precedents

The first finding is a hypothesis. The team's own history is the cheapest way to check it.

1. List the search terms: the symptom in the reporter's words, the module, the customer, and the exact error text.
2. Search the incident index first (`kb/incidents/INDEX.md`), then the tracker through MCP. Include closed and won't-fix tickets.
3. Read the likely matches in full, comments included. A title match is not a precedent.
4. For each match, say whether it has the **same cause** or only the **same symptom**. The same symptom on the same module can have a different cause each time, so check the current cause against current data.
5. Report in this format, then stop and wait:

| Ticket | Same symptom? | Same cause? | What fixed it | What it changes about our hypothesis |
|---|---|---|---|---|

If nothing matches, say what you searched for. "No precedents found" without the search terms can't be checked.

Read only: do not comment on, link or edit any ticket.
