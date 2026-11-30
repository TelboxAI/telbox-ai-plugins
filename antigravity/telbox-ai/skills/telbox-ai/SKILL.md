---
name: telbox-ai
description: Telbox AI milestone walkie-talkie, card, and silent updates, live two-way replies, and phone approval gates on Telbox for unattended or away-from-desk coding sessions. Activate when the user mentions Telbox AI, Telbox updates, walkie mode, walk-away mode, phone approvals, or mobile updates.
---

# Telbox AI Workflow

This plugin connects Antigravity to your **Telbox** mobile app as its own named Connected Bot (`Antigravity`), backed by Telbox's remote `https://api.telbox.ai/mcp` server plus an interactive **Telbox AI UI (`ui://telbox-ai/app.html`)** inside Customizations, chat, the side-pane `+` menu, and the left sidebar (`[Telbox AI](sidecar://telbox-ai/telbox-panel/)`).

## Zero-CLI Onboarding (First Run)

- **Never ask the user to run terminal login commands first.**
- If `telbox_status` reports `authenticated: false` (or `telbox_checkin` returns `not_authenticated`), call **`telbox_connect`** immediately!
- `telbox_connect` renders an interactive **Telbox AI card** directly inside chat (scan QR inside **Telbox -> Settings -> Profile -> My devices -> Link a device**, or sign in via browser with Email).
- When paired via the in-app QR code, **Telbox AI** automatically activates your `Antigravity` chat with zero extra steps.

## Available MCP Tools

1. `telbox_status`: Inspect connection state, bot status, active mode (`silent` | `card` | `walkie`), local TTS readiness, and open/update the **Telbox AI** UI panel.
2. `telbox_connect`: Render the interactive Telbox sign-in card (QR code + 1-tap approval) when `authenticated: false`.
3. `telbox_configure_checkin`: Switch between:
   - `silent`: Appends milestone receipts to your bot chat with **no push alert**.
   - `card` *(default)*: Sends a concise milestone card; supports numbered `options` and text or voice-note replies.
   - `walkie`: Synthesizes a concise spoken audio brief **locally on this machine** (zero server TTS cost, stamped `declared_origin="generated"`) alongside the written summary, and posts a silent written receipt whenever you reply by voice.
   - Optional flags: `auto_stop_checkin` (end-of-turn walk-away continuation) and `gate_destructive_commands` (`PreToolUse` phone approval gate).
4. `telbox_checkin`: Send a milestone update (`milestone`, `summary`, optional `question`, optional `options`, `expect_reply`).
5. `telbox_request_approval`: Require explicit confirmation (`APPROVE <4-char-code>` or `REJECT`) on Telbox before high-blast-radius commands; `critical` risk actions require the 4-character code when replying by voice.
