# Telbox AI

Send milestone updates from Claude to your **Telbox** mobile app, read your replies in a dedicated bot chat, and pause for your confirmation on steps you explicitly choose to hold.

This plugin packages a skill plus a remote Streamable HTTP MCP connection to `https://api.telbox.ai/mcp` using OAuth 2.0. It installs no local binaries, runs no hooks or shell commands, and runs no background processes.

## Requirements

- A Telbox account and the Telbox app on your phone (iOS or Android).
- A Claude client that supports remote MCP servers with OAuth (for example Claude Code, Claude desktop, or claude.ai).
- Port `48736` available locally during OAuth sign-in in Claude Code so the browser can return the authorization callback.

## Connect

1. Install the **Telbox AI** plugin, then open `/mcp` in Claude Code and select **telbox** (or connect **telbox** in your Claude client settings).
2. Your browser opens Telbox to sign in and review the requested OAuth scopes (`bots:manage`, `bot_messages:write`, `bot_messages:read`). Select **Allow** to connect.
3. Ask Claude to send a check-in on Telbox. Claude registers its bot (`Claude Code`) and its dedicated chat appears in Telbox at once: allowing the connection in step 2 already approved it.

## Example prompts

1. **Milestone updates while tests run:**
   > Run the unit test suite and send me a short milestone update on Telbox once the run finishes.

2. **Decision card with phone reply:**
   > Compare the two caching options and send me a Telbox card with numbered choices (1 or 2), then wait up to 5 minutes for my reply before editing code.

3. **User-requested confirmation before a step:**
   > Draft the release notes first. Before tagging the release, send a confirmation card to my phone on Telbox and wait for my Approve or Reject reply.

4. **Ring me if the card waits:**
   > Before deploying, send me an approval card on Telbox. If I have not answered in 2 minutes, ring my phone about it.

Confirmation cards are an explicit, user-requested conversational pause inside the skill workflow. They never modify, override, or bypass Claude's built-in permission prompts, safety guardrails, or sandbox controls.

## What it does

- **Check-ins**: posts concise milestone updates or numbered choice cards to the bot's dedicated chat in Telbox when you ask.
- **Replies**: reads your tapped card choice, typed message, or transcribed voice note in that bot chat only while Claude is actively waiting for your reply.
- **Confirmations**: posts a one-time confirmation code card when you ask Claude to wait for phone confirmation before a step, then records an explicit receipt (`APPROVED`, `DENIED`, or `EXPIRED`).
- **Rings (Telbox Plus, Telbox 2.2 or later)**: when Claude is stuck waiting on one of those cards, it can ring your phone with a Telbox call. Answer, and a voice reads the card to you: answer by voice, or tap for high and critical approvals. It rings only if you turned on **Can ring me** for this bot in Telbox (**Settings -> Connected apps**), for the risk levels and quiet hours you chose. A missed call leaves the card in the chat.

[Documentation and local bridge options](https://telbox.ai/integrations/coding-bridge/?utm_source=claude_directory&utm_medium=marketplace&utm_campaign=coding_agents#install).

## Troubleshooting

- **OAuth sign-in fails or times out**: confirm port `48736` is free on your computer, then run `/mcp`, select **telbox**, and restart sign-in.
- **Bot stays `pending`, `declined`, or `revoked`**: open the Telbox mobile app, go to **Settings -> Connected apps**, and allow or re-enable the **Coding Agent** bot.
- **Waiting for a reply times out**: `wait_for_bot_updates` uses bounded 25-second waits and stops when the window you requested ends. Reply in Telbox and ask Claude to check Telbox again when you return.
- **No phone notification arrives**: confirm the message appears in the bot's chat in Telbox, then check your phone's notification permission and Focus or Do Not Disturb settings.

## Data and privacy

The plugin sends only the milestone summaries, confirmation cards, and status labels needed for the Telbox updates you request, and reads only replies from the bot's dedicated chat in your Telbox account. It does not read other Telbox chats, does not run in the background, and does not read Claude's memory, chat history, or unrelated files. If you answer a ring, the Telbox app sends the card's text and what you say on the call to our AI provider, Google (Gemini API), so the voice can talk with you. Your Claude client manages the OAuth token in its own credential store. Disconnect at any time in Telbox under **Settings -> Connected apps** or by removing the plugin.

- Privacy policy: https://telbox.ai/privacy/
- Terms of service: https://telbox.ai/terms/
- Support: https://telbox.ai/support/ (`support@telbox.ai`)

## License

MIT. See `LICENSE`.
