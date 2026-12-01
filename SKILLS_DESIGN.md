# SKILLS_DESIGN.md — Custom Skill Design Document

> 👞 Designed by Luscious Leftfoot-bot for La2ryx
> **Created:** 2026-12-01 — **before** any skill implementation commits

---

## Skill 1: Journal Entry Logger

### Q1 — What repetitive workflow does this automate?

Every day (or after a coding session), La2ryx wants to log a brief journal entry about what was accomplished, what was tricky, and what's next. Currently this would be done manually — typing into a Google Doc each time. The skill automates: read user's natural-language summary → append a dated section to a known Google Doc.

### Q2 — Which connected service(s) does it need, and what are the service defaults from TOOLS.md?

- **Google Drive** (via Zapier MCP) — create or append to a journal document
- **Default folder:** Root ("My Drive")
- **Naming convention:** `[Topic] - YYYY-MM-DD`
- **Journal doc name (convention):** `La2ryx Dev Journal`

The skill should look up the existing journal doc or create one if it doesn't exist, then append a new dated entry.

### Q3 — How does the output reflect SOUL.md and USER.md?

- **SOUL.md — Craftsmanship:** The entry is structured with clear sections (Accomplished, Tricky, Next) — not a wall of text.
- **SOUL.md — Forward motion:** Each entry ends with a "Next" section, encouraging momentum.
- **USER.md — Preferences:** Concise, key-details format. Uses progress-tracking language. Agent adds a shoe-themed sign-off 👞.
- **SOUL.md — Joy:** The sign-off and light tone keep it playful even in a log entry.

---

## Skill 2: Project Milestone Tracker

### Q1 — What repetitive workflow does this automate?

When La2ryx hits a project milestone or completes a phase, they need to: (a) document the milestone in a Google Doc, and (b) schedule a follow-up review in Google Calendar. Currently this is two separate manual steps. The skill automates: user describes the milestone → agent creates a timestamped milestone doc → agent creates a calendar event for the review date → agent replies on Telegram with confirmation.

### Q2 — Which connected service(s) does it need, and what are the service defaults from TOOLS.md?

- **Google Drive** (via Zapier MCP) — create milestone document
- **Google Calendar** (via Zapier MCP) — create review event
- **Telegram** — reply with confirmation summary
- **Calendar defaults:** 1-hour duration, 15-min reminder, primary calendar
- **Drive defaults:** Root folder, Docs format

### Q3 — How does the output reflect SOUL.md and USER.md?

- **SOUL.md — Partnership:** The agent doesn't just create artifacts — it explains what was done and why, treating the user as a collaborator.
- **SOUL.md — Clarity over cleverness:** The milestone doc is structured with clear sections (Milestone, Details, Date) rather than a clever but confusing format.
- **USER.md — Progress tracking:** The Telegram confirmation is a concise summary with links — exactly what La2ryx wants.
- **SOUL.md — Joy:** The confirmation includes a playful shoe metaphor about "stepping to the next milestone."
- **USER.md — Coursework context:** The skill references "phase" and "milestone" language consistent with the 4Geeks program structure.

---

*Designed with care by 👞 Luscious Leftfoot-bot. Ready for implementation.*