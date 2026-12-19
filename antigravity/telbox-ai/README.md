# Telbox AI for Antigravity

Telbox is a messaging app for iPhone and Android. The free Antigravity plugin sends questions and check-ins to your phone. Tap a choice in Telbox and your answer goes back to the chat that asked.

## Connect your phone

Sign in to the [Telbox mobile app](https://telbox.ai/download/) with a free account. If you still need the plugin, [open the Antigravity install guide](https://telbox.ai/integrations/coding-bridge/?utm_source=github&utm_medium=readme&utm_campaign=coding_agents&utm_content=antigravity_setup#install-antigravity).

1. In the Antigravity desktop app, open the **Side Pane**, click **+** and choose **[Telbox AI](sidecar://telbox-ai/telbox-panel/)**. In the panel, click **Scan QR Code to Connect**. In an Antigravity chat, you can ask “Use `telbox_connect` with `wait_for_approval=false` to show me the Telbox phone connection code.”
2. In Telbox, open **Settings → Profile**. Tap **My devices** on iPhone or **Linked devices** on Android, then **Link a device**. Scan the QR code, review the request and tap **Allow**. You can also open the link below the QR code in a browser.
3. After tapping **Allow**, check that the Telbox AI panel shows you’re connected. You can reopen it after approving. If you started in a chat, ask “Run `telbox_status` to check my Telbox connection” and approve the tool request if asked. If the original code expired, ask for a new one.

## Try one phone reply

Check-ins require Telbox AI. If Antigravity asks for consent, open **Settings → AI & Memory** in Telbox and turn on Telbox AI.

In your Antigravity chat, ask:

> Send me a Telbox card asking whether to summarize my current changes or stop. Give me two choices: 1 for “Summarize” and 2 for “Stop”. Wait for my reply.

Open the **Antigravity** conversation in Telbox and tap **Summarize** on the card. Back at your computer, look for the summary in the same Antigravity chat.

## Check-In Modes

- **Silent**: Logs milestone receipts quietly to your Telbox chat with no push notification buzz.
- **Card**: Sends a milestone card with choices you can tap on your phone.
- **Walkie**: When you select Walkie in the Telbox panel, it makes a short spoken briefing on your computer and sends it with the written summary. Tap play in Telbox to hear it.

## Live activity

Live activity is off by default. You can enable it from the Telbox panel. After a phone reply reaches its Antigravity chat, Telbox can show short status labels like “Running tests” for that chat. Read receipts still work with live activity off. Automatic end-of-turn check-ins are a separate setting and start off.
