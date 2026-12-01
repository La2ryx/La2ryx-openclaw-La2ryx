# Skill: Journal Entry Logger

**Agent:** Luscious Leftfoot-bot (👞)  
**Designed for:** La2ryx  
**Based on design:** `SKILLS_DESIGN.md` — Skill 1

---

## Purpose

Automate appending a dated journal entry to La2ryx's development journal in Google Drive, based on a natural-language summary provided via Telegram.

## Trigger

User sends a message like:
- *"Log my journal for today: finished the Zapier setup, had trouble with rate limits, next step is end-to-end test."*
- *"Journal entry: refactored the AGENTS.md, need to review openclaw doctor output tomorrow."*

## Workflow

1. User provides a natural-language summary (via Telegram)
2. Skill parses the summary into three sections: **Accomplished**, **Tricky**, **Next**
3. Skill locates or creates the Google Doc named `La2ryx Dev Journal` in Drive
4. Skill appends a dated entry in this format:
   ```
   ## 2026-12-01

   **Accomplished**
   - Finished Zapier MCP setup

   **Tricky**
   - OpenRouter rate limits required retry logic

   **Next**
   - Run end-to-end test

   👞 — Luscious Leftfoot-bot
   ```
5. Skill replies on Telegram with confirmation: *"Journal logged for 2026-12-01 ✅"*

## Service Dependencies

| Service | Action | Via |
|---|---|---|
| Google Drive | Find or create `La2ryx Dev Journal` doc | Zapier MCP |
| Google Drive | Append content to existing doc | Zapier MCP |
| Telegram | Reply with confirmation | Native OpenClaw channel |

## Configuration References

- **TOOLS.md** — document naming convention: `[Topic] - YYYY-MM-DD`
- **USER.md** — prefers concise, key-details format
- **SOUL.md** — craftsmanship (structured sections), forward motion (ends with "Next"), joy (shoe sign-off)

## Validation

- Run skill with a real journal summary
- Verify the Google Doc has the appended entry with correct date and sections
- Verify Telegram confirmation is received