---
name: telbox-ai
description: Telbox AI milestone walkie-talkie, card, and silent updates, live two-way replies, and phone approval gates on Telbox for unattended or away-from-desk coding sessions. Activate when the user mentions Telbox AI, Telbox updates, walkie mode, walk-away mode, phone approvals, or mobile updates.
---

# Telbox AI Workflow

This plugin connects Antigravity to your **Telbox** mobile app as its own named Connected Bot (`Antigravity`), backed by Telbox's remote `https://api.telbox.ai/mcp` server plus the interactive **Telbox AI side panel** in the Side Pane `+` menu (`[Telbox AI](sidecar://telbox-ai/telbox-panel/)`).

## Zero-CLI Onboarding (First Run)

- **Never ask the user to run terminal login commands first.**
- If `telbox_status` reports `authenticated: false` or a check-in returns `not_authenticated`, start pairing before sending a check-in.
- In an Antigravity chat, call `telbox_connect` with `wait_for_approval: false` and show the returned consent link and matching code. In the CLI, set `open_browser: true` to open the consent page as well.
- After the developer taps **Allow**, call `telbox_status` to finish that request. If it is pending, point them to the original request. Ask for a new code if it expired. If they decline, stop. Developers who started from the Telbox AI side panel can reopen it after approving.
- To scan the code, open **Settings → Profile** in Telbox. Tap **My devices** on iPhone or **Linked devices** on Android, then **Link a device**. Scan the code, review the request and tap **Allow**. You can also sign in with email in your browser.

## Available MCP Tools

1. `telbox_status`: Inspect connection state, bot status, active mode (`silent` | `card` | `walkie`), and local text-to-speech readiness. Open the Telbox AI side panel separately to change settings.
2. `telbox_connect`: Start phone pairing from desktop or CLI using the first-run instructions above.
3. `telbox_configure_checkin`: Narrow settings for the current workspace, such as turning off live activity, using Silent mode, or holding phone replies until a chat is waiting. The owner uses the Telbox side panel to select Walkie or turn on automatic check-ins, live activity, or phone approval for matching commands. Walkie generates the spoken brief locally and sends it with the written update.
4. `telbox_checkin`: Send a milestone update (`milestone`, `summary`, optional `question`, optional `options`, `expect_reply`). With `expect_reply`, a question that waits about a minute with no answer rings the user's phone once by itself, if they allowed this bot to ring them for medium risk, and they can answer out loud. When the user asks to be called, pass `ring: true` with the whole summary; never use an approval for that. The voice on the call knows only the card and your last few messages in the chat: write the point first, then why it matters, what you recommend and the answers to what the user is likely to ask.
5. `telbox_request_approval`: Require explicit confirmation (`APPROVE <4-char-code>` or `REJECT`) on Telbox before high-blast-radius commands. Ask the developer to tap **Approve** or **Reject** on the card. The approval button includes the request code. Continue only if the tool confirms approval. If the card waits about a minute with no answer, Telbox rings the user's phone once by itself, if they allowed this bot to ring them for that risk level, and they answer by voice or by tapping the card (high and critical approvals, and any command a voice cannot read out word for word, need a tap). Pass `ring: true` only when you are blocked on the answer and the user would want to be interrupted now: it rings right away instead of after a minute. If the user's account can't be rung yet, the card simply waits in the chat. If you need more than one approval, put the others in `also`: the user answers them all in one call, and you do only those that come back approved.
6. `telbox_draft_message`: Prepare a draft for one of the user's own Telbox chats, only when they ask. Nothing is sent: they approve, edit or reject it in Telbox. It works only for chats they picked for this bot (Telbox: Settings, Connected apps, this bot, Draft messages); call it with no arguments to list them.
