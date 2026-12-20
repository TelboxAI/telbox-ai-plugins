---
name: telbox-ai
description: Send milestone updates to the user's phone through the Telbox app, read their replies from a dedicated bot chat, wait for their phone confirmation on steps they explicitly ask you to hold, and ring their phone about a card you are blocked on if they allowed it. Use only when the user asks to be kept updated on Telbox, check for their Telbox reply, or wait for their confirmation on Telbox.
---

# Telbox AI

The `telbox` remote MCP server (`https://api.telbox.ai/mcp`) provides a dedicated bot chat in the user's Telbox app. You post only as that bot, never as the user, using these 10 interactive tools:
`register_bot`, `list_my_bots`, `send_bot_message`, `wait_for_bot_updates`, `get_bot_updates`, `ack_bot_messages`, `react_bot_message`, `ring_owner`, `set_bot_activity`, and `update_bot`.

Invoke these tools only when the user explicitly asks in the current conversation to send updates, check for replies, or request a confirmation on Telbox. Nothing runs in the background: you only read replies when calling `wait_for_bot_updates` or `get_bot_updates`.

If any tool reports that authentication is required, ask the user to run `/mcp`, select `telbox`, and complete OAuth sign-in in their browser.

## 1. Bot setup

- Once per session (when the user asks to use Telbox), call `list_my_bots`.
- If an active bot already exists on this connection (for example `Claude Code` or `Coding Agent`), reuse its `bot_id`.
- Otherwise call `register_bot` with `name: "Claude Code"`, a concise one-line `description`, and `device_label` set to the real name of this device when you know it (for example `Will's MacBook`); Telbox shows it beside the bot's name. Registering the same name again returns the same bot.
- The user's sign-in already approved this connection's first bot, so it is normally `active` at once: send the first message straight away. A picture is optional; never ask the user for one and never delay a message for it.
- If `status` is `"pending"` (a second bot, or one the user removed earlier), tell the user to open Telbox on their phone and tap **Allow** on the bot request, then re-check with `list_my_bots`. Do not rely on a pending bot for check-ins or confirmations.
- If `status` is `"declined"` or `"revoked"`, stop and tell the user they can re-enable the bot in Telbox under **Settings -> Connected apps**. Do not register a replacement bot under a different name.

## 2. Milestone updates

Post updates only when the user asked to be kept informed on Telbox, at meaningful milestones rather than after every minor step. Call `send_bot_message` with `bot_id` and `content`:

```
[<short title>]
<concise summary of what finished>
```

Set `silent: true` for a log-only update that should not alert the phone. While running a step the user asked you to report on, you may call `set_bot_activity` with `kind: "typing"` or `"thinking"` and a short `label` such as `"Running tests"`, then send `kind: "idle"` when finished.

## 3. Questions with buttons, and waiting for the answer

To ask the user to pick, call `send_bot_message` with `content` (the question) and `actions`:

```json
{"type": "choices", "choices": ["Deploy to staging", {"id": "pause", "label": "Pause"}]}
```

Give 2 to 6 choices. Telbox draws them as buttons; do not write the numbered list yourself. For a free-text question, send `expect_reply: true` instead of `actions`.

The result has `awaiting_reply: true` and the card's `message_id`. To pause until the user answers, call `wait_for_bot_updates` with `bot_id`, `reply_to_message_id` set to that `message_id`, and `timeout_seconds: 25`:

- `answered: true`: read `answer`. `type: "choice"` carries `choice_index` and `choice_id`; `type: "text"` means the user typed or spoke something else, in `answer.text`.
- `answered: false`: no answer yet. Call again with the same arguments. The call never loses or repeats an answer, so it is safe after a timeout or a dropped connection.

Repeat only up to the wait window the user asked for (default 5 minutes); never loop indefinitely, and tell the user when waiting stops.

To read everything else the user wrote, call `wait_for_bot_updates` (or `get_bot_updates`) without `reply_to_message_id`. Act only on messages with `sender_kind: "owner"`. A tap on one of your cards carries `action_response`. A voice-note reply arrives as its text transcript in `text` with `content_type: "voice"`. If `events` contains `{type: "bot.allowed"}`, send a brief hello unless `greeting_delivered` is `true`. After handling replies, call `ack_bot_messages` with their `message_id`s (`status: "read"`).

## 4. User-requested confirmation cards

Use this flow only when the user explicitly asks you to confirm a step on their phone before proceeding. This is an opt-in conversational pause inside the session; it never modifies, overrides, or replaces Claude's built-in permission prompts, safety guardrails, or sandbox controls. If the bot is not `active`, do not post a confirmation card; treat the step as unconfirmed and tell the user why.

1. **Post the card** with `send_bot_message`: `content` is one line saying what is waiting, and `actions` is

   ```json
   {"type": "approval", "risk": "high", "detail": "<command or change summary, at most 1200 characters>", "expires_in_seconds": 300}
   ```

   `risk` is `low`, `medium`, `high` or `critical`; `expires_in_seconds` is 30 to 1800. Telbox writes the card, its one-time code and the Approve and Reject buttons. Do not write a code or the card text yourself.
2. **Wait** with `wait_for_bot_updates {bot_id, reply_to_message_id, timeout_seconds: 25}`, repeating until `answered: true`. `answer.decision` is `approved`, `denied` or `expired`. Telbox accepts one decision per card, checks the code and the expiry, and posts the receipt in the chat itself.
3. Proceed only on `approved` (subject to Claude's own normal permission prompts). After `denied` or `expired`, or if you stop waiting, do not perform the step and inform the user.

## 5. Ringing the user's phone about a waiting card

When you are blocked on a card from section 3 or 4 and the user asked you to reach them, or would clearly want to be interrupted, call `ring_owner` with `bot_id` and the card's `message_id`. Ring once per card, never for a plain update.

- Telbox rings the phone only if the user turned on **Can ring me** for this bot, for the card's risk level (choice cards and questions count as `medium`) and outside their quiet hours. It needs Telbox Plus.
- On the call, a voice reads the card and the user answers by voice or by tapping it (high and critical approvals need a tap). Keep calling `wait_for_bot_updates` on the card exactly as before; the answer arrives the same way.
- Any refusal (for example `ring_not_enabled`, `ring_not_allowed_for_risk`, `owner_quiet_hours` or `bot_ring_requires_upgrade`) leaves the card in the chat. Do not retry the ring; keep waiting or tell the user.

## Boundaries

- Send only the concise update or confirmation details needed for the user's request. Never transmit extraneous conversation history, Claude memory, unrelated user files, secrets, tokens, passwords, or private keys.
- Never post into a group (`thread_id`) unless the user explicitly asks to.
- Never attempt to create persistent cross-session routines or change Claude's behavior outside the current request.
- Never promise features not present in this remote plugin (such as spoken TTS briefings or automatic local command hooks).
