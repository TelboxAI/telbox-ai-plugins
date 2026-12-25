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

Antigravity must be open on your computer. After an update of this plugin, quit and reopen Antigravity.

## Check-In Modes

- **Silent**: Logs milestone receipts quietly to your Telbox chat with no push notification buzz.
- **Card**: Sends a milestone card with choices you can tap on your phone.
- **Walkie**: When you select Walkie in the Telbox panel, it makes a short spoken briefing on your computer and sends it with the written summary. Tap play in Telbox to hear it.

## Phone approvals and rings

- **Approvals**: ask Antigravity to check with you before a deploy or another risky step. Approve or reject the card in Telbox. Antigravity waits because you asked it to. To have risky commands held back until you approve them, turn on **Phone approval gate for risky commands** in the Telbox panel.
- **Rings (Telbox 2.2 or later)**: when Antigravity has waited about a minute for your answer to a question or an approval, it can ring your phone once with a Telbox call. You can also ask Antigravity to call you with a summary. Answer, and an AI voice reads the request to you: answer questions and approve simple low- and medium-risk steps by voice, and tap to approve everything else. It rings only if you turned on **Can ring me** for this agent in Telbox (**Settings → Connected apps**), for the risk levels and quiet hours you chose. A question counts as medium risk. The Free plan includes 3 answered one-minute calls a month; paid plans include more. If your account can't be rung yet, the card simply waits in the chat. A missed call leaves the request in the chat. When you answer, the request's text and what you say on the call go to our AI provider, Google (Gemini API).

## Good to know

- If you use two computers with the same Telbox account, keep Antigravity open on only one of them while you answer from your phone. The other one can take your message.
- If you close Antigravity at the moment it fetches your messages, Telbox can ask you to send a message again.

## Live activity

Live activity is off by default. You can enable it from the Telbox panel. After a phone reply reaches its Antigravity chat, Telbox can show short status labels like “Running tests” for that chat. Read receipts still work with live activity off. Automatic end-of-turn check-ins are a separate setting and start off.
