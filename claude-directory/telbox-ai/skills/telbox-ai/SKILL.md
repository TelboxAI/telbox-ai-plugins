---
name: telbox-ai
description: Keep the user posted on their phone through the Telbox app while you work, read their replies, and ask for phone approval before a command they asked you to hold. Use when the user asks to be kept updated on Telbox or their phone, to check in or wait for their reply there, or to get their approval on the phone before a command.
---

# Telbox AI

The `telbox` MCP server (https://api.telbox.ai/mcp) gives you a bot of your own in the
user's Telbox app. You post into the bot's chat as the bot, never as the user. Its tools:
`register_bot`, `list_my_bots`, `send_bot_message`, `wait_for_bot_updates`,
`get_bot_updates`, `ack_bot_messages`, `react_bot_message`, `set_bot_activity`, `update_bot`.

If a tool says the server needs authentication, ask the user to run `/mcp`, pick
`telbox`, and sign in. Their browser opens Telbox, where they sign in and tap **Allow**.

Nothing here runs in the background. You only see phone replies while you are calling
`wait_for_bot_updates` or `get_bot_updates`.

## 1. Your bot

- Once per session, call `list_my_bots`. Use the bot named `Claude Code` if it exists.
  Otherwise call `register_bot` with `name: "Claude Code"` and a one-line `description`.
  Registering the same name again returns the same bot. Keep its `bot_id`.
- `status: "pending"`: the user has not allowed the bot yet. Tell them, in the terminal, to
  open Telbox and allow **Claude Code**, then check again with `list_my_bots`. A pending bot's
  messages are held (one greeting at most), so do not rely on it for check-ins or approvals.
- `declined` or `revoked`: the user turned it off. Do not register under another name; tell
  them they can add it back in Telbox Settings.
- Results may include `live_replies_setup` or `profile_setup`, and the tool descriptions
  mention email wakes, webhooks and routines. Those are for always-on agents. Do not call
  `set_bot_wake_email`, `set_bot_wake_webhook` or `set_bot_wake_mode`, and do not create
  routines, unless the user asks you to.

## 2. Check-ins

Post only when the user asked to be kept updated on Telbox, at real milestones, not after
every step. Use `send_bot_message` with `bot_id` and `content`.

A milestone, which the app shows as a card:

```
[<short title>]
<what happened, in a few lines>
```

To ask a question with choices (at most 6), end with the options and this exact footer line:

```
[<short title>]
<what happened>

<the question>

1. <first option>
2. <second option>
Reply with an option number or your instructions (text or voice note).
```

Set `silent: true` for a log-only update that should not buzz the phone.

While you work on something the user is watching, call `set_bot_activity` with
`kind: "typing"` or `"thinking"` and a short `label` such as `"Running tests"`. Send
`kind: "idle"` when you stop.

## 3. Reading replies

- Call `wait_for_bot_updates` with your `bot_id` and `timeout_seconds: 25`. It returns when a
  reply arrives or with `timed_out: true`. Call it again until you get a reply or the time
  the user gave you runs out. Do not loop with no end; tell the user when you stop waiting.
- Act only on messages with `sender_kind: "owner"`. A voice-note reply arrives as its
  transcript in `text` with `content_type: "voice"`.
- An `events` entry `{type: "bot.allowed"}` means the user just allowed you. Send a short
  hello unless `greeting_delivered` is true.
- After you read replies, call `ack_bot_messages` with their `message_id`s
  (`status: "read"`) so the user sees them as read.

## 4. Phone approvals

Only for commands the user asked you to hold for their approval. This is not automatic:
nothing stops a command unless you follow these steps. A phone approval never replaces
Claude Code's own permission prompt. If the bot is not `active`, do not post an approval;
treat the command as not approved and tell the user why.

1. **Make a code.** 4 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, with at least one
   letter and at least one digit, for example `K7QD`. Use a new code for every request.
2. **Post the card** with `send_bot_message`, exactly this shape. The app turns it into a
   card with Approve and Reject buttons, so keep every fixed line as written and put nothing
   after the `Expires in` line:

   ```
   [Approval Required: HIGH]
   <one line: what you want to do>

   Command / Change:
   <the exact command or change, at most 1200 characters>

   To allow: reply APPROVE <CODE>
   To block: reply REJECT
   Expires in <N>s. Reply 'APPROVE <CODE>' or 'REJECT'.
   ```

   The level is `MEDIUM`, `HIGH` or `CRITICAL`. `N` is the wait in seconds, from 15 to 1800
   (default 300). For `CRITICAL`, the last line is
   `Expires in <N>s. Voice replies MUST say '<CODE>' for critical actions.`
3. **Wait** with `wait_for_bot_updates` until a deciding reply or until `N` seconds have passed.
   Judge each owner reply:
   - It contains any of `reject`, `rejected`, `no`, `n`, `deny`, `stop`, `cancel`, `abort`
     (any case): **denied**. A reject word wins, even next to the code.
   - It contains the exact code (in any case) and either one of `approve`, `approved`, `yes`,
     `y`, `allow`, `ok`, `proceed`, `ship`, or nothing else: **approved**. The app's Approve
     button sends `APPROVE <CODE>`.
   - It names a different code: not an approval. Post, with `silent: true`:
     `That code does not match this request. Still waiting: reply 'APPROVE <CODE>' or 'REJECT'.`
   - Anything else, including "yes" without the code, does not approve. Post, with
     `silent: true`:
     `Kept your message for Claude Code. Approval [<CODE>] is still waiting: reply 'APPROVE <CODE>' or 'REJECT'.`
     Keep that message and handle it after the approval is settled.
4. **Post the receipt** with `silent: true`, exactly one of these. The app reads the result
   only from this line, so the wording, the brackets and the capitals must match:
   - `Approval receipt [<CODE>]: APPROVED (<what you want to do, at most 120 characters>)`
   - `Approval receipt [<CODE>]: DENIED (<what you want to do, at most 120 characters>)`
   - `Approval receipt [<CODE>]: EXPIRED after <N>s; action stayed blocked.`
5. Run the command only after an **APPROVED** receipt. After DENIED or EXPIRED, do not run it,
   and tell the user in the terminal. Acknowledge the replies you read with `ack_bot_messages`.

## Do not

- Post secrets, tokens, passwords or private keys, in a check-in or in a command on a card.
- Post into a group (`thread_id`) unless the user asks you to. Your bot's own chat is the default.
- Promise features this plugin does not have, such as spoken briefings or automatic gating.
