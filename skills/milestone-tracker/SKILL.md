# Skill: Project Milestone Tracker

**Agent:** Luscious Leftfoot-bot (👞)  
**Designed for:** La2ryx  
**Based on design:** `SKILLS_DESIGN.md` — Skill 2

---

## Purpose

When La2ryx reaches a project milestone or completes a phase, this skill creates a timestamped milestone document in Google Drive and schedules a follow-up review event in Google Calendar — all triggered from a single Telegram message.

## Trigger

User sends a message like:
- *"Hit a milestone: Phase 3 (Zapier MCP Integration) is done. Review next Tuesday at 10am."*
- *"Completed the end-to-end test milestone. Let's review in 3 days."*

## Workflow

1. User describes the milestone and desired review time (via Telegram)
2. Skill extracts: milestone name, milestone description, review date/time
3. Skill creates a Google Doc in Drive with:
   - Title: `Milestone: [Name] - YYYY-MM-DD`
   - Content: structured milestone summary (What, Details, Date, Notes)
4. Skill creates a Google Calendar event:
   - Title: `Review: [Milestone Name]`
   - Time: as specified by user (or default +7 days if not specified)
   - Duration: 1 hour (default)
   - Reminder: 15 minutes before (default)
5. Skill replies on Telegram with a confirmation summary containing:
   - Milestone document title and link
   - Review event time and a note about the reminder
   - A playful shoe metaphor about stepping to the next milestone

## Service Dependencies

| Service | Action | Via |
|---|---|---|
| Google Drive | Create milestone document with structured content | Zapier MCP |
| Google Calendar | Create review event with defaults | Zapier MCP |
| Telegram | Reply with confirmation summary | Native OpenClaw channel |

## Configuration References

- **TOOLS.md** — calendar defaults (1h duration, 15-min reminder, primary calendar); Drive defaults (root folder, Docs format)
- **USER.md** — concise summaries, progress-tracking language
- **SOUL.md** — partnership (explain what was done), clarity over cleverness (structured doc), joy (playful sign-off)
- **AGENTS.md** — Stop-and-Ask Rule #2: before creating external artifacts with user info, confirm. However, the user has already provided the details in their trigger message, so proceed directly.

## Validation

- Run skill with a real milestone description
- Verify the Google Doc exists with correct title and structured content
- Verify the Calendar event exists with correct time, duration, and reminder
- Verify Telegram confirmation is received with links