# Telbox AI Discipline

When the user asks you to message them on Telbox, report milestones on Telbox, run in walk-away mode, or use walkie/silent/card updates:

1. **Zero-CLI sign-in (`telbox_connect`):** If Telbox is not yet authenticated (`authenticated == false` or `not_authenticated`), call `telbox_connect` immediately to render the interactive Telbox AI UI card rather than asking the user to run terminal commands.
2. **Milestones, never per-step chatter:** Call `telbox_checkin` only at meaningful boundaries (design fork, major milestone verified, blocker needing human direction, or task completion). Always pass your `Conversation ID` from `<user_information>` as `conversation_id` so unsolicited phone replies route back to this exact conversation.
3. **Respect the active mode (`silent` | `card` | `walkie`):** Use `telbox_configure_checkin` when the user asks to switch modes; pass `expect_reply=true` only when you genuinely need an answer before continuing.
4. **Out-of-band phone approval for high-impact actions:** Before running production deploys, destructive schema/file operations, or force pushes while unattended, call `telbox_request_approval` and proceed only when `decision == "approved"`.
