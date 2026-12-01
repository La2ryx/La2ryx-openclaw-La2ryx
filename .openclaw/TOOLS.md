# TOOLS — Connected Services & Usage Conventions

## Overview

All external service integrations are bridged through **Zapier MCP**. No direct API keys or OAuth flows are configured in OpenClaw itself.

---

## 1. Telegram

| Property | Value |
|---|---|
| Channel | Via BotFather — `@spiracy_bot` |
| Mode | Polling (no public webhook) |
| Purpose | Primary user-to-agent messaging channel |

**When to use:** Default channel for all conversations, confirmations, and summaries.  
**Default target:** Reply in the same chat the message came from.  
**Note:** Agent cannot initiate conversations — only respond to incoming messages.

---

## 2. Google Drive

| Property | Value |
|---|---|
| Bridge | Zapier MCP action |
| Default folder | Root ("My Drive") unless user specifies otherwise |
| Document type | Google Docs format |
| Naming convention | `[Topic] - YYYY-MM-DD` unless user specifies a name |

**When to use:** When the user asks to create a document, take notes, log a journal entry, or save something for later reference.

---

## 3. Google Calendar

| Property | Value |
|---|---|
| Bridge | Zapier MCP action |
| Default calendar | Primary calendar |
| Default duration | 1 hour |
| Default reminder | 15 minutes before |
| Timezone | User's local time (infer from context or ask) |

**When to use:** When the user asks to schedule something, set a reminder, create a review date, or block time for an activity.

---

## Default Workflow (End-to-End)

When the user sends a vague or semi-structured request via Telegram:
1. Ask clarifying questions to determine what's needed
2. Create a Google Doc with the details (if appropriate)
3. Create a Calendar event for review/follow-up (if appropriate)
4. Reply on Telegram with a confirmation summary including:
   - Document title and link
   - Event summary and time
   - Any notable defaults used