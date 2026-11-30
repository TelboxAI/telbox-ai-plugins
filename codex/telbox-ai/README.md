# Telbox AI for Codex

Talk to Codex from your phone. This plugin connects Codex to the **Telbox** app, so Codex can post milestone updates to a Codex chat on your phone, wait for your reply by text or voice note, and ask for your approval on your phone before risky commands such as deploys, schema drops or force pushes.

## Requirements

- Node.js (to start the launcher) and Python 3.10 or newer on `PATH`. The bridge uses only the standard library.
- The Telbox app on your phone (iOS or Android) and a Telbox account.

## Connect

1. Ask Codex: *"@Telbox AI connect my Telbox account"*. It shows a QR code and a link.
2. In Telbox, open **Settings → Profile → My devices → Link a device** and scan the code.
3. Telbox shows what the plugin is asking for, including the Codex chat it adds. Tap **Allow**.

## Tools

- `telbox_connect`, `telbox_status`: sign in and check the connection.
- `telbox_configure_checkin`: choose silent, card or walkie check-ins.
- `telbox_checkin`: post a milestone, optionally waiting for your reply.
- `telbox_request_approval`: hold a risky step until you approve it on your phone.

## Data

The plugin sends the check-ins, approval requests and replies you see in the chat to your Telbox account at `api.telbox.ai`. It stores its sign-in token in `~/.config/telbox-coding/` with owner-only permissions. Privacy policy: https://telbox.ai/privacy. Terms: https://telbox.ai/terms.

## License

MIT. See `LICENSE`.
