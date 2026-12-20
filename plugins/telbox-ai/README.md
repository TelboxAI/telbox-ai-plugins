# Telbox AI for Claude Code

Talk to Claude Code from your phone. This plugin connects Claude Code to the **Telbox** app, so Claude Code can post milestone updates to a Claude Code chat on your phone, wait for your choice on a card, and ask for your approval on your phone before it runs a risky command.

## Requirements

- Python 3.10 or newer on `PATH` (the bridge uses only the standard library).
- The Telbox app on your phone (iOS or Android) and a Telbox account.

## Connect your phone

Sign in to the [Telbox mobile app](https://telbox.ai/download/) with a free account. If you still need the plugin, [open the Claude Code install guide](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=claude_code_setup#install-claude-code).

1. In a new Claude Code chat, ask “Use `telbox_connect` with `wait_for_approval=false` to show me the Telbox phone connection code.”
2. In Telbox, open **Settings → Profile**. Tap **My devices** on iPhone or **Linked devices** on Android, then **Link a device**. Scan the QR code, review the request and tap **Allow**. You can also open the link below the QR code in a browser.
3. After tapping **Allow**, ask Claude Code “Run `telbox_status` to check my Telbox connection.” You can reopen Claude Code first. Approve the tool request if Claude Code asks. If the original code expired, ask for a new one.

## Try one phone reply

In your Claude Code chat, ask:

> Send me a Telbox card asking whether to summarize my current changes or stop. Give me two choices: 1 for “Summarize” and 2 for “Stop”. Wait for my reply.

Open the **Claude Code** conversation in Telbox and tap **Summarize** on the card. Back at your computer, look for the summary in the same Claude Code chat.

## What it does

- **Check-ins**: silent receipts, cards with numbered choices, or a spoken walkie briefing generated on your computer.
- **Replies**: tap a card choice in the Claude Code chat. On iPhone you can also type your answer.
- **Approvals**: the `PreToolUse` hook can hold a command until you approve it on your phone. Commands you have not approved fall through to Claude Code's normal permission prompt; the plugin never approves anything by itself.
- **Rings (Telbox Plus, Telbox 2.2 or later)**: when Claude Code is stuck waiting for your approval, it can ring your phone with a Telbox call. Answer, and an AI voice reads the request to you: approve low- and medium-risk steps by voice, and tap to approve high and critical ones. It rings only if you turned on **Can ring me** for this agent in Telbox (**Settings → Connected apps**), for the risk levels and quiet hours you chose. A missed call leaves the request in the chat.

## Data

The plugin sends the check-ins, approval requests and replies you see in the chat to your Telbox account at `api.telbox.ai`. When you answer a ring, the request's text and what you say on the call go to our AI provider, Google (Gemini API), so the voice can talk with you. It stores its sign-in token in `~/.config/telbox-coding/` with owner-only permissions. Privacy policy: https://telbox.ai/privacy. Terms: https://telbox.ai/terms.

## License

MIT. See `LICENSE`.
