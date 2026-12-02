# Telbox AI for coding agents

Talk to your coding agent from your phone ([full guide](https://telbox.ai/integrations/coding-bridge/)). Telbox AI connects **Antigravity**, **Claude Code** and **Codex** to the [Telbox](https://telbox.ai) mobile app. Your agent posts milestone updates to a chat on your phone, waits for your reply by text or voice note, and asks for your approval on your phone before it runs a risky step such as a deploy, a schema drop or a force push.

**Start with a free Telbox account.** Setup, text check-ins and replies are included. Your coding host's own account and workspace requirements apply.

[Install](#install) · [Download a versioned bundle and checksums](https://github.com/TelboxAI/telbox-ai-plugins/releases) · [Watch the 20-second demo](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=demo_video#watch) · [Try the browser preview](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents#preview)

| Agent | Plugin folder | Name |
|---|---|---|
| Antigravity (Google) | [`antigravity/telbox-ai`](antigravity/telbox-ai) | Telbox AI |
| Claude Code (Anthropic) | [`plugins/telbox-ai`](plugins/telbox-ai) | telbox-ai |
| Codex (OpenAI) | [`codex/telbox-ai`](codex/telbox-ai) | Telbox AI |

[`claude-directory/telbox-ai`](claude-directory/telbox-ai) is a lighter Claude Code edition for Anthropic's plugin directory: a skill plus the hosted Telbox MCP server, with nothing installed or run on your computer. It has no hooks, walkie briefings or local panel. See its README.

## What you need

- The Telbox app on your phone ([App Store](https://apps.apple.com/app/id6770280447) or [Google Play](https://play.google.com/store/apps/details?id=ai.telbox.android)) and a Telbox account.
- Python 3.10 or newer on `PATH`. The bridge uses only the Python standard library.
- Node.js, for Antigravity and Codex (it starts the bridge).

## Install

### Antigravity

For a manual install, copy the `antigravity/telbox-ai` folder into `~/.gemini/config/plugins/` and restart Antigravity.

### Claude Code

This repository is a Claude Code plugin marketplace. In Claude Code:

```
/plugin marketplace add TelboxAI/telbox-ai-plugins
/plugin install telbox-ai@telbox
```

### Codex

Add this repository as a plugin marketplace, then install the plugin:

```bash
codex plugin marketplace add https://github.com/TelboxAI/telbox-ai-plugins
codex plugin add telbox-ai@telbox
```

The plugin source is in `codex/telbox-ai`.

## Connect your phone

1. In Codex or Claude Code, ask your agent: *"Connect my Telbox account and wait for me to approve it."* This tells the agent to use `telbox_connect` with `wait_for_approval=true`. In Antigravity, open the **Telbox AI** side panel and click **Scan QR Code to Connect**.
2. In Telbox on your phone, open **Settings → Profile → My devices → Link a device** and scan the code.
3. Telbox shows what the plugin is asking for, including the chat it adds for your agent. Tap **Allow**. That one tap signs the plugin in and turns the chat on.

No phone nearby? Open the link under the QR code in a browser and approve there.

## Try a first check-in

Once your account is connected, paste this into the agent you just linked:

> Send a Telbox card that says "Phone connected", with 1 for Continue and 2 for Stop. Wait for my reply.

Open the chat for that agent on your phone and reply **1**. Check that your reply reaches the coding session.

## What it does

- **Check-ins.** Choose how your agent reports milestones:
  - **Silent**: a quiet receipt in your Telbox chat, no notification.
  - **Card**: a short card with numbered choices you can answer by text or voice note.
  - **Walkie**: a spoken briefing, generated on your computer, alongside the written summary.
- **Replies.** Answer in the agent's chat by text, voice note or quote-reply. Your reply goes to the conversation that sent the message.
- **Live status.** While your agent works, the chat shows what it is doing, such as *Running tests*, and clears when it stops.
- **Approvals.** Before a risky step the agent asks on your phone with a short code. Reply `APPROVE <code>` to continue or `REJECT` to stop. Nothing is approved without you: in Claude Code, a command you have not approved falls through to Claude Code's normal permission prompt.

## Tools

The plugin runs a local MCP server with these tools:

| Tool | What it does |
|---|---|
| `telbox_connect` | Shows the QR code and link to sign in. |
| `telbox_status` | Reports whether the plugin is connected. |
| `telbox_configure_checkin` | Switches between silent, card and walkie check-ins. |
| `telbox_checkin` | Posts a milestone, optionally waiting for your reply. |
| `telbox_request_approval` | Holds a risky step until you approve it on your phone. |

## Example prompts

- "Connect my Telbox AI account"
- "Send me a check-in when the tests pass"
- "Run the migration, but ask me on my phone first"
- "Switch Telbox AI to walkie mode for this workspace"
- "Wait for my instructions on Telbox"

## Your data

The plugin sends the check-ins, approval requests and replies you see in the chat to your Telbox account at `api.telbox.ai`. It keeps its sign-in token on your computer in `~/.config/telbox-coding/`, readable only by you. Walkie briefings are generated on your computer. The local panel listens only on `127.0.0.1`.

- Privacy policy: https://telbox.ai/privacy
- Terms: https://telbox.ai/terms

## Learn more and contact us

- Full guide and how it works: https://telbox.ai/integrations/coding-bridge/
- Questions: info@telbox.ai
- Bugs and feature requests: open an issue in this repository.

## License

MIT. See [`LICENSE`](LICENSE).
