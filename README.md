# Telbox AI for Codex, Claude Code and Antigravity

Telbox is a messaging app for iPhone and Android. Its free plugin puts check-ins from Codex, Claude Code and Antigravity in one phone inbox. Each coding tool has its own Telbox chat. Tap a choice on a card to answer the session waiting for it.

On your phone? Get Telbox for [iPhone](https://apps.apple.com/app/id6770280447?ppid=983f0e2f-a6c1-4e30-8e43-163db392a3dc) or [Android](https://play.google.com/store/apps/details?id=ai.telbox.android). Then [choose your coding tool and share its setup link](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=mobile_install#install).

[Install the free plugin](#install) · [Agent calls, opening soon](https://telbox.ai/agent-calls/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=agent_calls_top) · [Try a sample reply in your browser](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=interactive_preview#preview) · [Download a plugin ZIP](#plugin-downloads)

[Watch Codex and Antigravity share one Telbox inbox](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=two_agents_demo#two-agents) (22 seconds). We choose the retry tests for Codex and the currency tests for Antigravity in the Telbox iPhone simulator. Both test runs pass in the sessions that asked.

<a href="https://telbox.ai/integrations/coding-bridge/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=coding_agents&amp;utm_content=two_agents_demo#two-agents"><img src="docs/images/telbox-two-agents.jpg" width="260" alt="Watch two test decisions reach Codex and Antigravity from the same Telbox inbox"></a>

Setup, text check-ins and card replies are included with a free Telbox account. Your coding tool’s account and workspace requirements apply.

## What you need

- The Telbox app on your phone and a free Telbox account.
- Python 3.10 or newer on `PATH`. The bridge uses only the Python standard library.
- Node.js, for Antigravity and Codex (it starts the bridge).

## Install

[Codex](#codex) · [Claude Code](#claude-code) · [Antigravity](#antigravity)

### Codex

[Watch a 17-second Codex demo](https://telbox.ai/watch/codex-reply/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=codex_original_chat_wide). A reply to an earlier check-in on an iPhone simulator reaches the Codex chat that asked. The page lets you try a sample reply without an account.

**Using Codex on Free or Go?** OpenAI includes Codex on both plans. A free Telbox account includes text check-ins and card replies. To use the plugin, you need Codex on your computer and permission to install marketplace plugins. [Check Codex plans and plugin access](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).

Using the ChatGPT desktop app? [Install from the Telbox AI marketplace in Codex](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=codex_desktop_install#codex-desktop-setup) if your app shows **Add a marketplace**.

For the GitHub install in your terminal, check that `git --version` works, then run these commands there. You can also [install from the Codex ZIP](#codex-zip-setup) without Git.

```bash
codex plugin marketplace add https://github.com/TelboxAI/telbox-ai-plugins
codex plugin add telbox-ai@telbox
```

[Watch the 49-second Codex setup walkthrough](https://telbox.ai/watch/codex/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=codex_setup_walkthrough). See a Telbox reply start two tests in the same Codex session, then follow the install and iPhone pairing steps.

If you have the ChatGPT desktop app on your Mac and `codex` is missing from your terminal, [use the CLI bundled with the app](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=mac_codex_setup#codex-mac-setup).

The plugin source is in `codex/telbox-ai`.

### Claude Code

For the GitHub install, check that `git --version` works in your terminal, then run these commands in Claude Code. You can also [install from the Claude Code ZIP](#claude-code-zip-setup) without Git.

```
/plugin marketplace add TelboxAI/telbox-ai-plugins
/plugin install telbox-ai@telbox
```

Then [link your phone](#connect-your-phone) and [try your first phone reply](#try-a-first-check-in).

[Watch two tests start from a phone reply](https://www.youtube.com/shorts/d7QYZgzns9w) (22 seconds, iPhone simulator). Both pass in the same Claude Code session.

[Try a sample Claude Code reply in your browser](https://telbox.ai/integrations/coding-bridge/?demo=claude-code&utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=claude_code_phone_demo#preview). No account needed.

#### Claude Code ZIP setup

Unzip the [Claude Code ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-claude-code.zip). Open a terminal in the extracted folder that contains `.claude-plugin` and `plugins`.

```sh
claude plugin marketplace add "$PWD"
claude plugin install telbox-ai@telbox
```

Open a new Claude Code session, [link your phone](#connect-your-phone), and [send a first check-in](#try-a-first-check-in).

### Antigravity

[Watch a phone reply start two Antigravity tests](https://telbox.ai/watch/antigravity/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=antigravity_watch). The reply comes from Telbox on an iPhone simulator and the same CLI session runs both tests.

[Try a sample Antigravity reply in your browser](https://telbox.ai/integrations/coding-bridge/?demo=antigravity&utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=antigravity_phone_demo#preview). No account needed.

The Antigravity CLI uses Git to install from GitHub. Make sure `git --version` works in your terminal, then run the install command.

```sh
agy plugin install https://github.com/TelboxAI/telbox-ai-plugins/tree/v0.1.17/antigravity/telbox-ai
```

Open a new Antigravity chat, then [link your phone](#connect-your-phone).

#### Antigravity ZIP setup

[Download the Antigravity ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-antigravity.zip) and unzip it. Open a terminal in the folder that contains the extracted `telbox-ai` folder. Run these commands.

```sh
agy plugin install ./telbox-ai
agy plugin list
```

Check that Telbox AI 0.1.17 or newer is enabled, then [link your phone](#connect-your-phone). This install works without Git. If you use the Antigravity app, [follow the app ZIP setup guide](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=antigravity_zip_setup#antigravity-zip).

## Connect your phone

1. **Get your phone ready.** Sign in to Telbox and finish setup. Choose **Turn on Telbox AI** during setup if you want to receive coding check-ins. If your iPhone offers Face ID, you can tap **Not now** and set it up later.
2. **Request a QR code.** On a computer with a browser, paste this into a new Codex, Claude Code or Antigravity CLI chat.

   > Connect my Telbox account. Use `telbox_connect` with `open_browser=true` and `wait_for_approval=true`. Wait for me to approve it.

   In the Antigravity desktop app, open the **Side Pane**, click **+** and choose **Telbox AI**. In the panel, click **Scan QR Code to Connect**.
3. **Approve on your phone.** In Telbox, open **Settings → Profile**. Tap **My devices** on iPhone or **Linked devices** on Android, then **Link a device**. Scan the QR code, review the request and tap **Allow**.

   You can also open the link below the QR code on your phone. If it opens in a browser, tap **Open in the Telbox app**. If Telbox asks you to sign in, finish signing in and reopen that same link. Check that the code on your phone matches the code on your computer before tapping **Allow**. If the code expired, ask the agent for a new one.
4. **Wait for confirmation.** Keep the coding chat or Antigravity side panel open until it confirms the connection. Then open the agent's new chat in Telbox.

If the coding tool closes before pairing finishes, reopen it and ask it to run `telbox_status`. If it says disconnected, repeat the pairing prompt in step 2. Match the new code on your phone, tap **Allow**, and keep the tool open until it confirms the connection.

Approved but still disconnected? [Follow the connection recovery steps](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=connection_help#connect).

## Try a first check-in

**Check-ins require Telbox AI.** If your agent asks you to enable it, open **Settings → AI & Memory** on your phone, turn on **Telbox AI**, and try again.

Once your account is connected, open a project with a test you can rerun. Paste this into the agent you just linked.

> Pick one existing test you can rerun. Use `telbox_checkin` in Card mode with `expect_reply=true`. Name the test and offer “Rerun the test” or “Pause here”. If I choose “Rerun the test”, run it and show the result here.

Open that agent's chat in Telbox and tap **Rerun the test**. The test result should appear in the coding session that sent the card.

Bring one project and a teammate to a [free 20-minute setup session](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=guided_pilot#teams).

## Plugin downloads

[Use the install commands](#install) to add Telbox to your coding tool. For a manual download, choose the ZIP for your tool.

- **Codex** · [Download the latest marketplace ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-codex-marketplace.zip) · [ZIP setup](#codex-zip-setup) · [SHA-256](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/SHA256SUMS.txt) · [Source](codex/telbox-ai)
- **Claude Code** · [Download the latest ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-claude-code.zip) · [ZIP setup](#claude-code-zip-setup) · [SHA-256](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/SHA256SUMS.txt) · [Source](plugins/telbox-ai)
- **Antigravity** · [Download the latest ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-antigravity.zip) · [ZIP setup](#antigravity-zip-setup) · [SHA-256](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/SHA256SUMS.txt) · [Source](antigravity/telbox-ai)

### Codex ZIP setup

Unzip the [Codex marketplace ZIP](https://github.com/TelboxAI/telbox-ai-plugins/releases/latest/download/telbox-ai-codex-marketplace.zip). Open a terminal in the extracted folder that contains `telbox-ai` and run:

```sh
codex plugin marketplace add "$PWD"
codex plugin add telbox-ai@telbox
```

Open a new Codex chat, then [link your phone](#connect-your-phone).

## What it does

- **Check-ins.** Choose how your agent reports milestones:
  - **Silent**: a quiet receipt in your Telbox chat, no notification.
  - **Card**: a short card with choices you can tap on your phone.
  - **Walkie**: a spoken briefing, generated on your computer, alongside the written summary. Tap play in Telbox to hear it.
- **Replies.** Tap a choice to answer the session that sent the card. On iPhone you can also type a reply. In the Android agent chat, use a card with choices.
- **Live status.** While your agent works, the chat shows what it is doing, such as *Running tests*, and clears when it stops.
- **Agent calls (opening soon).** If a question or an approval has waited about a minute, your agent will be able to ring you in Telbox, with no phone number to buy. You choose which agent may ring and when. On a call, high-risk steps need a tap. [Try a sample call](https://telbox.ai/agent-calls/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=agent_calls).
- **Approvals.** Before a risky step the agent asks on your phone with a short code. Use the approval card to approve or reject that request. Nothing is approved without you: in Claude Code, a command you have not approved falls through to Claude Code's normal permission prompt.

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

- [Full setup guide and how it works](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=full_guide#install)
- Questions: info@telbox.ai
- Bugs and feature requests: open an issue in this repository.

## License

MIT. See [`LICENSE`](LICENSE).
