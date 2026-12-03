# Telbox AI for Claude Code

Check in with Claude Code from your phone. This plugin connects Claude Code to the
**Telbox** app: Claude Code gets a bot called **Claude Code** with its own chat in Telbox,
where it can post milestone updates, read your card choices or the replies you type on iPhone, and post an approval card before a command you asked it to hold.

The plugin is a skill plus a connection to the Telbox server at `https://api.telbox.ai/mcp`.
It installs nothing on your computer and runs no commands of its own.

## Requirements

- A Telbox account and the Telbox app on your phone (iOS or Android).
- A recent Claude Code that supports pre-registered OAuth clients for remote MCP servers.
- Port 48736 free on your computer during sign-in (Claude Code listens there for the
  browser to hand back the sign-in).

## Connect

1. Install the plugin, then run `/mcp` in Claude Code and choose **telbox**.
2. Your browser opens Telbox. Sign in if asked, check what Claude Code is asking for
   (create its bot, post as that bot, read your replies in its chat), and tap **Allow**.
3. Ask Claude Code something like *"Keep me posted on Telbox while you work"*. The first
   time, Telbox asks you on your phone to allow the **Claude Code** bot. Tap **Allow**.

## What it does

- **Check-ins**: milestone updates in the Claude Code chat, or a question with numbered
  choices you can tap.
- **Replies**: Claude Code reads the option you tap, or the reply you type on iPhone, while it is waiting for you.
  It does not watch the chat in the background.
- **Approvals**: when you ask Claude Code to hold a command for your approval, it posts a
  card with a one-time code and waits for **Approve** or **Reject**, then posts the outcome.
  Approval is something Claude Code follows from the skill's instructions, not an enforced
  gate, and it never replaces Claude Code's own permission prompts.

[Full local plugin setup guide](https://telbox.ai/integrations/coding-bridge/?utm_source=claude_directory&utm_medium=marketplace&utm_campaign=coding_agents#install).

## Data

Claude Code sends Telbox the check-ins, approval cards and replies you see in the chat, and
reads only your messages in its own bot chat. Claude Code stores the sign-in token in its
own credential store. To disconnect, remove the app in Telbox under
**Settings → Connected apps**, or remove the plugin.

Privacy policy: https://telbox.ai/privacy. Terms: https://telbox.ai/terms.
Support: support@telbox.ai.

## License

MIT. See `LICENSE`.
