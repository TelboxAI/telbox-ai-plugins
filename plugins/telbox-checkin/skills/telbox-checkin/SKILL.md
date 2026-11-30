---
name: telbox-checkin
description: Milestone walkie-talkie, card, and silent check-ins plus phone approval gates on Telbox for Claude Code. Use when the user asks to report milestones to Telbox, run in walkie or walk-away mode, or gate destructive commands via phone approval.
---

# Telbox AI for Claude Code

Connects Claude Code to your **Telbox** app as a dedicated **Claude Code** Connected Bot over `https://api.telbox.ai/mcp`:

- **`telbox_connect`**: Zero-CLI sign-in! Call this whenever `authenticated: false` to automatically open the Telbox consent page (`#user_code=...`) in the default browser and complete RFC 8628 device authorization (`wait_for_approval=true`).
- **`telbox_status`**: Inspect auth status, active check-in mode (`silent` | `card` | `walkie`), and local TTS readiness.
- **`telbox_configure_checkin`**: Switch modes (`silent`, `card`, `walkie`), toggle `auto_stop_checkin` (end-of-turn phone continuation via `Stop` hook), or toggle `gate_destructive_commands` (`PreToolUse` Bash approval gate).
- **`telbox_checkin`**: Post major milestone updates (`milestone`, `summary`, optional `question`, optional `options`, `expect_reply`).
- **`telbox_request_approval`**: Require out-of-band confirmation (`APPROVE <4-char-code>` or `REJECT`) on Telbox before high-blast-radius operations.
