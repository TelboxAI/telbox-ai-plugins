---
name: telbox-ai
description: Telbox AI milestone walkie-talkie, card, and silent updates, live two-way replies, and phone approval gates on Telbox for unattended or away-from-desk coding sessions. Activate when the user mentions Telbox AI, Telbox updates, walkie mode, walk-away mode, phone approvals, or mobile updates.
---

# Telbox AI Workflow

This plugin connects Antigravity to your **Telbox** mobile app as its own named Connected Bot (`Antigravity`), backed by Telbox's remote `https://api.telbox.ai/mcp` server plus an interactive **Telbox AI UI (`ui://telbox-ai/app.html`)** inside Customizations, chat, the side-pane `+` menu, and the left sidebar (`[Telbox AI](sidecar://telbox-ai/telbox-panel/)`).

## Zero-CLI Onboarding (First Run)

- **Never ask the user to run terminal login commands first.**
- If `telbox_status` reports `authenticated: false` or a check-in returns `not_authenticated`, start pairing before sending a check-in.
- In Antigravity desktop, call `telbox_connect` to show the sign-in card in chat. Keep it open while the developer approves the request.
- In Antigravity CLI, call `telbox_connect` with `open_browser: true` and `wait_for_approval: true`. Wait for the result. If the code expires, ask the developer to start pairing again.
- To scan the code, open **Settings → Profile** in Telbox. Tap **My devices** on iPhone or **Linked devices** on Android, then **Link a device**. Scan the code, review the request and tap **Allow**. You can also sign in with email in your browser.

## Available MCP Tools

1. `telbox_status`: Inspect connection state, bot status, active mode (`silent` | `card` | `walkie`), local TTS readiness, and open/update the **Telbox AI** UI panel.
2. `telbox_connect`: Start phone pairing from desktop or CLI using the first-run instructions above.
3. `telbox_configure_checkin`: Switch between:
   - `silent`: Appends milestone receipts to your bot chat with **no push alert**.
   - `card` *(default)*: Sends a concise milestone card; supports numbered `options` and text or voice-note replies.
   - `walkie`: Synthesizes a concise spoken audio brief **locally on this machine** (zero server TTS cost, stamped `declared_origin="generated"`) alongside the written summary, and posts a silent written receipt whenever you reply by voice.
   - Optional flags: `auto_stop_checkin` (end-of-turn walk-away continuation) and `gate_destructive_commands` (`PreToolUse` phone approval gate).
4. `telbox_checkin`: Send a milestone update (`milestone`, `summary`, optional `question`, optional `options`, `expect_reply`).
5. `telbox_request_approval`: Require explicit confirmation (`APPROVE <4-char-code>` or `REJECT`) on Telbox before high-blast-radius commands; `critical` risk actions require the 4-character code when replying by voice.
