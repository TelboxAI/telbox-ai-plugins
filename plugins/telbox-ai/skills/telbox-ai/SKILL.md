---
name: telbox-ai
description: Milestone walkie-talkie, card, and silent check-ins plus phone approval gates on Telbox for Claude Code. Use when the user asks to link Telbox, report milestones to Telbox, run in walkie or walk-away mode, or gate destructive commands via phone approval.
---

# Telbox AI for Claude Code

Connects Claude Code to your **Telbox** app as a dedicated **Claude Code** Connected Bot over `https://api.telbox.ai/mcp`:

- **`telbox_connect`**: When the user wants to link Telbox and the bridge is signed out, call it with `wait_for_approval=false`. Show the returned consent link and matching code. Ask the user to review the request and tap **Allow** in Telbox. When they confirm, call `telbox_status` to finish the same connection. If it is pending, point them to the original request. Ask for a new code if it expired. If they decline, stop.
- **`telbox_status`**: Inspect auth status, active check-in mode (`silent` | `card` | `walkie`), and local TTS readiness.
- **`telbox_configure_checkin`**: Switch modes (`silent`, `card`, `walkie`), toggle `auto_stop_checkin` (end-of-turn phone continuation via `Stop` hook), or toggle `gate_destructive_commands` (`PreToolUse` Bash approval gate).
- **`telbox_checkin`**: Post major milestone updates (`milestone`, `summary`, optional `question`, optional `options`, `expect_reply`).
- **`telbox_request_approval`**: Require out-of-band confirmation (`APPROVE <4-char-code>` or `REJECT`) on Telbox before high-blast-radius operations. If the card waits about a minute with no answer, Telbox rings the user's phone once by itself, if they allowed this bot to ring them for that risk level, and they answer by voice or by tapping the card. Pass `ring: true` only when you are blocked on the answer and the user would want to be interrupted now: it rings right away instead of after a minute.
- **`telbox_draft_message`**: Prepare a draft for one of the user's own Telbox chats, only when they ask. Nothing is sent: they approve, edit or reject it in Telbox. It works only for chats they picked for this bot (Telbox: Settings, Connected apps, this bot, Draft messages); call it with no arguments to list them.
