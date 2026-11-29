# OpenClaw Configuration Notes

**Agent:** Luscious Leftfoot-bot (👞)  
**Project:** La2ryx-openclaw-La2ryx  
**Date:** 2026-11-29

---

## Configuration Choices

- **LLM Provider:** OpenRouter (litellm proxy on `localhost:4000`) — chosen for flexibility in model selection and easy swapping between providers without changing agent config.
- **Model:** `gpt-6-luna` via OpenRouter — selected as a capable, instruction-following model suitable for agentic workflows.
- **Messaging Channel:** Telegram via BotFather — free, fast, token-based auth integrates cleanly with OpenClaw's messaging interface.
- **Service Bridge:** Zapier MCP — chosen over direct Google API integration to keep the project configuration-only (no custom OAuth code). Zapier provides pre-built Google Drive and Calendar actions exposed as MCP tools.
- **Persona:** Shoe-themed agent (Luscious Leftfoot-bot) — adds personality and makes the submission memorable.

## Issues Encountered

- OpenRouter rate limits required adding retry logic at the litellm proxy layer.
- Telegram bot webhook mode vs polling: polling was simpler for local development and avoided exposing a public webhook endpoint.
- Google account permissions: using a dedicated test account avoided conflicts with personal Google data and simplified OAuth consent flows.

## Verification

All integrations were verified independently before the end-to-end test:
1. Agent responds to local console queries ✅
2. Telegram messages received and replied to ✅
3. Zapier MCP tools listed and callable ✅
4. Google Drive document created via agent ✅
5. Google Calendar event created via agent ✅
6. Full end-to-end workflow executed from single Telegram message ✅