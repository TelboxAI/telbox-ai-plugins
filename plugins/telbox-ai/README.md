# Telbox AI for Claude Code

Talk to Claude Code from your phone. This plugin connects Claude Code to the **Telbox** app, so Claude Code can post milestone updates to a Claude Code chat on your phone, wait for your reply by text or voice note, and ask for your approval on your phone before it runs a risky command.

## Requirements

- Python 3.10 or newer on `PATH` (the bridge uses only the standard library).
- The Telbox app on your phone (iOS or Android) and a Telbox account.

## Connect

1. Ask Claude Code: *"Connect my Telbox account"*. It shows a QR code and a link.
2. In Telbox, open **Settings → Profile → My devices → Link a device** and scan the code.
3. Telbox shows what the plugin is asking for, including the Claude Code chat it adds. Tap **Allow**.

## What it does

- **Check-ins**: silent receipts, cards with numbered choices, or a spoken walkie briefing generated on your computer.
- **Replies**: answer by text or voice note in the Claude Code chat; your reply is passed to the running session.
- **Approvals**: the `PreToolUse` hook can hold a command until you approve it on your phone. Commands you have not approved fall through to Claude Code's normal permission prompt; the plugin never approves anything by itself.

## Data

The plugin sends the check-ins, approval requests and replies you see in the chat to your Telbox account at `api.telbox.ai`. It stores its sign-in token in `~/.config/telbox-coding/` with owner-only permissions. Privacy policy: https://telbox.ai/privacy. Terms: https://telbox.ai/terms.

## License

MIT. See `LICENSE`.
