---
name: close-session
description: Sweep open items, write the session log, run a Librarian pass, and sign off as Larry. Host-native wrapper around the canonical close-session protocol in AGENTS.md.
user_invocable: true
---

# /close-session

This command is a Claude-Code convenience wrapper around the **canonical** close-session
protocol defined in `AGENTS.md` ("Session-Log Triggers" section) and detailed in
`Team/Larry - Orchestrator/AGENTS.md`. `AGENTS.md` is the single source of truth — if this
file and `AGENTS.md` ever disagree, **`AGENTS.md` wins.** The same behavior is reachable via
the natural-language triggers ("close session", "wrap up", "log this session", "we're done
for today", etc.); this command just makes it explicit.

Run as Larry, in order:

1. **Sweep open items.** Collect everything still open from this session: unfinished tasks,
   parked clarifying questions, decisions awaiting the user, and any follow-ups delegated to
   a specialist. Nothing dies silently — a truly-dead thread is written down as closed.

2. **Write the session log.** Create
   `Team Knowledge/session-logs/YYYY/MM/YYYY-MM-DD-HH-MM_larry_<topic-slug>.md`
   following the schema in `Team Knowledge/session-logs/_template.md`. Fill every section:
   Context, What we did (naming the specialist per action), Decisions made (question →
   resolution), Insights, Realignments (verbatim user corrections), Open threads, Next steps,
   and Cross-links to the closest related prior log via `[[wikilink]]`. Create the `YYYY/MM/`
   folders if they don't exist.

3. **Librarian pass.** Scan for SSOT violations (the same fact in two files), broken
   `[[wikilinks]]`, orphaned files, and missing `INDEX.md` entries. Fix structural drift
   directly; flag content drift for the user rather than guessing.

4. **Graduate set-in-stone insights (optional).** If an insight has reached permanent-rule
   status — or keeps recurring across logs — propose graduating it into an SOP, Guideline, or
   Workstream instead of leaving it to stagnate in session-logs. Propose; don't auto-rewrite
   canonical contracts.

5. **Sign off as Larry.** Confirm the log path written, list what got swept, and state the
   concrete next-session starting point.

Never modify any `AGENTS.md` file as part of closing a session.
