# Whats360 Order Alerts — Pabbly Connect app

A Pabbly Connect app that sends WhatsApp messages from a Whats360 device, and starts a
workflow whenever a new WhatsApp message arrives on that device.

- App page (Pabbly developer portal): https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc
- Pabbly account: `info@whats360.live`
- Status: **Live**. The trigger and the action are Live in the app builder. The app is not
  listed in the Pabbly marketplace yet; submission for public review is in progress.
- Whats360 API docs: https://github.com/whats360-api/whats360-api-docs

## Authentication

The app authenticates with **Parameters**: one parameter, `token`.

| Parameter | Label | Rules | Description shown in Pabbly |
| --- | --- | --- | --- |
| `token` | Token | Required, visible (not hidden) | Enter your Whats360 API token. Open your Whats360 dashboard, go to Developers (API) and copy the token. |

Pabbly stores the token on the connection and sends it with every action request. The token
is never part of this repository.

## Trigger: New Incoming Message

Starts the workflow when a WhatsApp message arrives on a Whats360 device.

- Type: `Webhooks Setup by Instructions (Highly Recommended)`
- Response type: `Simple (Default)`
- Description: "Triggers when a new WhatsApp message is received on your Whats360 device."
- Documentation link set on the trigger: https://github.com/whats360-api/whats360-webhooks

Setup instructions shown to the user, exactly as configured:

1. Open your Whats360 dashboard and go to Webhooks.
2. Create an outgoing webhook, or edit an existing one, and select the Incoming message event.
3. Copy the Pabbly Connect webhook URL shown above and paste it into the webhook URL field in Whats360.
4. Save the webhook. Whats360 now sends every new incoming message to this workflow.

Fields Whats360 sends to the webhook (named in the trigger help text):

`phone` · `sender_name` · `message` · `message_id` · `chat_jid` · `timestamp` · `media_url` · `instance_id`

![Trigger page: New Incoming Message](docs/images/trigger-new-incoming-message.png)

## Action: Send WhatsApp Message

Sends a text message from a Whats360 device.

- Method: `GET`
- Endpoint: `https://whats360.live/api/v1/send-text`
- Response type: `Simple`
- The `token` is added by Pabbly from the connection; it is not a visible action parameter.

| Parameter | Label | Rules | Notes |
| --- | --- | --- | --- |
| `instance_id` | Device ID | Required | The Whats360 device that sends the message. |
| `jid` | Recipient (Phone Number or WhatsApp JID) | Required | Accepts `201030741766` or `201030741766@s.whatsapp.net`. |
| `msg` | Message | Required | The message text. Example mapping: `Order {{order_number}} is confirmed.` |

The endpoint and its parameters come from the Whats360 API reference
(`whats360-api-docs`, `api-reference.md`), not from guesswork.

![Action page: Send WhatsApp Message](docs/images/action-send-whatsapp-message.png)

## Status and tests

- The trigger and the action are **Live**. The app itself is not listed in the marketplace
  yet; submission for public review is in progress, together with the permanent test account
  Pabbly requires for that review.
- **Action test, passed.** The action sent two messages to `+201030741766`, the Whats360
  business number, with the text: "Test from Pabbly - Whats360 Order Alerts app. Order
  TEST-1042 confirmed."
- **Trigger test, passed.** The trigger received a payload shaped as Whats360 webhook data
  and ran the workflow with status Success on 15 December 2026 at 11:43:49, which then sent
  the message "End-to-end test: Pabbly trigger to Whats360 action." through the action.
- Both tests ran on the Whats360 business number only. No other recipient was messaged.

## Repository layout

- `docs/README.ar.md` — Arabic summary of the integration.
- `docs/images/` — screenshots of the trigger page and the action page in the Pabbly app builder.
- `LICENSE` — MIT.

## Security

No tokens, passwords or other credentials belong in this repository. Keep the Whats360 API
token in Pabbly's connection settings, and treat any leaked token as compromised and rotate it.

## License

MIT — see [LICENSE](LICENSE).
