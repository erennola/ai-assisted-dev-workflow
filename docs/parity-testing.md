# Testing a rewrite against the legacy app

How I use an agent to find out whether a rewrite behaves like the system it replaces. I did this on a multi-tenant platform whose new version was built by another team. My job was to find the differences, not to fix them.

## Setup

- Both versions run locally in Docker, side by side, with a copy of **the same tenant's data**.
- The agent drives a browser with Playwright and walks the same journey on both, with the same user and role.
- One tenant per conversation. The next tenant is picked by which features it uses that haven't been covered yet, not by its size.

## Rules the agent follows

**1. Test and report only.** The output of a session is an issue with evidence and acceptance criteria. The agent doesn't touch application code, even when the fix looks obvious.

**2. Click, don't deep-link.** Start from the login page and move the way a user does. A URL you built yourself proves nothing about the user's path.

**3. The screen comes first. Code explains it afterwards.** An endpoint tells you what the query returns. Only the screen tells you what the user gets. In one cycle, every finding that came from walking the app held up, while several that came from reading code or data had to be corrected or withdrawn.

**4. Run both sides.** If the legacy side was never executed, the difference is a hypothesis and is labelled as one.

**5. Reproduce twice, then look for an existing issue.** Rule out local setup problems and intentional changes before filing.

**6. State the limits.** Local or staging, one user or a full population, clicked through or called directly. The reader needs to know what was *not* tested.

## Traps that cost real time

- **`click({ force: true })` hides bugs.** An invisible modal was blocking a button. Forcing the click turned that into a silent no-op, and the bug was almost missed. A plain click that times out is the signal.
- **`200 []` can mean broken.** An endpoint returned an empty list while the user was looking at an error dialog.
- **Notes go stale.** Before each session the agent fetches the main branch and checks the current status of every ticket it will touch. More than once a "known open" bug had been fixed the day before.
- **Cleanup is destructive too.** A test database that was meant to be kept got dropped at the end of a cycle. Now the agent needs an explicit OK for each database, by name.
