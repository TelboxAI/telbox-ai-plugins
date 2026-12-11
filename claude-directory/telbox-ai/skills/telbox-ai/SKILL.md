---
name: telbox-ai
description: Send milestone updates to the user's phone through the Telbox app, read their replies from a dedicated bot chat, and wait for their phone confirmation on steps they explicitly ask you to hold. Use only when the user asks to be kept updated on Telbox, check for their Telbox reply, or wait for their confirmation on Telbox.
---

# Telbox AI

The `telbox` remote MCP server (`https://api.telbox.ai/mcp`) provides a dedicated bot chat in the user's Telbox app. You post only as that bot, never as the user, using these 9 interactive tools:
`register_bot`, `list_my_bots`, `send_bot_message`, `wait_for_bot_updates`, `get_bot_updates`, `ack_bot_messages`, `react_bot_message`, `set_bot_activity`, and `update_bot`.

Invoke these tools only when the user explicitly asks in the current conversation to send updates, check for replies, or request a confirmation on Telbox. Nothing runs in the background: you only read replies when calling `wait_for_bot_updates` or `get_bot_updates`.

If any tool reports that authentication is required, ask the user to run `/mcp`, select `telbox`, and complete OAuth sign-in in their browser.

## 1. Bot setup

- Once per session (when the user asks to use Telbox), call `list_my_bots`.
- If an active bot already exists on this connection (for example `Coding Agent` or an existing `Claude Code` bot), reuse its `bot_id`.
- Otherwise call `register_bot` with `name: "Coding Agent"` and a concise one-line `description`. Registering the same name again returns the same bot.
- If `status` is `"pending"`, tell the user to open Telbox on their phone and tap **Allow** on the bot request, then re-check with `list_my_bots`. Do not rely on a pending bot for check-ins or confirmations.
- If `status` is `"declined"` or `"revoked"`, stop and tell the user they can re-enable the bot in Telbox under **Settings -> Connected apps**. Do not register a replacement bot under a different name.

## 2. Milestone updates and choice cards

Post updates only when the user asked to be kept informed on Telbox, at meaningful milestones rather than after every minor step. Call `send_bot_message` with `bot_id` and `content`.

Milestone card format:

```
[<short title>]
<concise summary of what finished>
```

Choice card format (at most 6 numbered options, ending with the exact footer line so the mobile app renders option buttons):

```
[<short title>]
<concise summary>

<the question>

1. <first option>
2. <second option>
Reply with an option number or your instructions (text or voice note).
```

Set `silent: true` for a log-only update that should not alert the phone. While running a step the user asked you to report on, you may call `set_bot_activity` with `kind: "typing"` or `"thinking"` and a short `label` such as `"Running tests"`, then send `kind: "idle"` when finished.

## 3. Reading replies

- Call `wait_for_bot_updates` with your `bot_id` and `timeout_seconds: 25`. It returns when a reply arrives or with `timed_out: true`. Repeat only up to the wait window the user asked for (default 5 minutes); never loop indefinitely, and tell the user when waiting stops.
- Act only on messages with `sender_kind: "owner"`. A user's voice-note reply arrives as its text transcript in `text` with `content_type: "voice"`.
- If `events` contains `{type: "bot.allowed"}`, send a brief hello unless `greeting_delivered` is `true`.
- After handling replies, call `ack_bot_messages` with their `message_id`s (`status: "read"`).

## 4. User-requested confirmation cards

Use this flow only when the user explicitly asks you to confirm a step on their phone before proceeding. This is an opt-in conversational pause inside the session; it never modifies, overrides, or replaces Claude's built-in permission prompts, safety guardrails, or sandbox controls. If the bot is not `active`, do not post a confirmation card; treat the step as unconfirmed and tell the user why.

1. **Generate a one-time code:** 4 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, including at least one letter and at least one digit (for example `K7QD`). Use a fresh code for each request.
2. **Post the card** with `send_bot_message` using this exact template (keep all fixed lines intact and add nothing after the `Expires in` line so Telbox renders Approve and Reject buttons):

   ```
   [Approval Required: HIGH]
   <one line: what step is waiting for confirmation>

   Command / Change:
   <concise command or change summary, at most 1200 characters>

   To allow: reply APPROVE <CODE>
   To block: reply REJECT
   Expires in <N>s. Reply 'APPROVE <CODE>' or 'REJECT'.
   ```

   Set the level to `MEDIUM`, `HIGH`, or `CRITICAL` and `N` between `15` and `1800` (default `300`). For `CRITICAL`, set the last line to:
   `Expires in <N>s. Voice replies MUST say '<CODE>' for critical actions.`
3. **Wait** with `wait_for_bot_updates` until a deciding owner reply arrives or `N` seconds elapse:
   - Contains any of `reject`, `rejected`, `no`, `n`, `deny`, `stop`, `cancel`, `abort` (case-insensitive): **denied** (reject words take precedence even if the code also appears).
   - Contains the exact code (case-insensitive) alone or alongside `approve`, `approved`, `yes`, `y`, `allow`, `ok`, `proceed`, or `ship`: **approved**.
   - Contains a different 4-character code: not an approval. Reply with `silent: true`:
     `That code does not match this request. Still waiting: reply 'APPROVE <CODE>' or 'REJECT'.`
   - Any other message (including `"yes"` without the code): not an approval. Reply with `silent: true`:
     `Kept your message for Coding Agent. Approval [<CODE>] is still waiting: reply 'APPROVE <CODE>' or 'REJECT'.`
4. **Post the receipt** with `silent: true` using one of these exact lines so the app records the final state:
   - `Approval receipt [<CODE>]: APPROVED (<summary, at most 120 characters>)`
   - `Approval receipt [<CODE>]: DENIED (<summary, at most 120 characters>)`
   - `Approval receipt [<CODE>]: EXPIRED after <N>s; action stayed blocked.`
5. Proceed only after posting an `APPROVED` receipt (subject to Claude's own normal permission prompts). After `DENIED` or `EXPIRED`, do not perform the step and inform the user. Acknowledge handled replies with `ack_bot_messages`.

## Boundaries

- Send only the concise update or confirmation details needed for the user's request. Never transmit extraneous conversation history, Claude memory, unrelated user files, secrets, tokens, passwords, or private keys.
- Never post into a group (`thread_id`) unless the user explicitly asks to.
- Never attempt to create persistent cross-session routines or change Claude's behavior outside the current request.
- Never promise features not present in this remote plugin (such as spoken TTS briefings or automatic local command hooks).
