# Whats360 Order Alerts — Pabbly Connect app

A Pabbly Connect app that sends WhatsApp messages from a Whats360 device, and starts a workflow
whenever a new WhatsApp message arrives on that device.

- Live app on Pabbly Connect: <https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>
- Status: **Live**. The trigger and the action are Live in the app builder. The app is not listed in
  the Pabbly marketplace yet; submission for public review is in progress.
- Whats360 API reference: <https://github.com/whats360-api/whats360-api-docs>
- Whats360 webhooks reference: <https://github.com/whats360-api/whats360-webhooks>

Everything in this repository describes that one live app. There is no second copy of it and no
separate version: if a page here and the app builder disagree, the app builder is right.

## Read in this order

1. **The app definition** — [`app-manifest.json`](app-manifest.json). Name, category, authentication,
   the trigger, the action, its parameters, the page links and where each secret lives. This is the
   file everything else follows.
2. **One page per screen**, in English and Arabic:
   - Trigger, New Incoming Message — [English](docs/en/trigger-new-incoming-message.md) · [العربية](docs/ar/trigger-new-incoming-message.md)
   - Action, Send WhatsApp Message — [English](docs/en/action-send-whatsapp-message.md) · [العربية](docs/ar/action-send-whatsapp-message.md)
   - Authentication and connection — [English](docs/en/authentication-connection.md) · [العربية](docs/ar/authentication-connection.md)
3. **The exported app definition** — [`export/whats360-order-alerts.pabbly-app.json`](export/whats360-order-alerts.pabbly-app.json),
   a machine-readable copy of the same definition with every instance value replaced by a
   placeholder. What was checked before it was committed is in
   [`export/SANITIZATION.md`](export/SANITIZATION.md).

The Arabic summary of the integration is still in [`docs/README.ar.md`](docs/README.ar.md).

## What the app does

**Trigger: New Incoming Message.** Type `Webhooks Setup by Instructions (Highly Recommended)`,
response `Simple (Default)`. The user points a Whats360 outgoing webhook at the Pabbly URL and the
workflow starts on every incoming message. Full page:
[English](docs/en/trigger-new-incoming-message.md) · [العربية](docs/ar/trigger-new-incoming-message.md).

**Action: Send WhatsApp Message.** `GET https://whats360.live/api/v1/send-text`, response `Simple`.
Parameters: `instance_id` (Device ID), `jid` (recipient number or WhatsApp JID), `msg` (message
text). The token is added by Pabbly from the connection. Full page:
[English](docs/en/action-send-whatsapp-message.md) · [العربية](docs/ar/action-send-whatsapp-message.md).

**Authentication.** Type `Parameters`, one parameter `token`, required and visible, with help text
that points the user to Developers (API) in the Whats360 dashboard. Pabbly stores the token on the
connection and sends it with every action request. Full page:
[English](docs/en/authentication-connection.md) · [العربية](docs/ar/authentication-connection.md).

## Status and tests

- The trigger and the action are **Live**. The app itself is not listed in the marketplace yet;
  submission for public review is in progress, together with the permanent test account Pabbly
  requires for that review.
- **Action test, passed.** The action sent two messages to the Whats360 business number, with the
  text: "Test from Pabbly - Whats360 Order Alerts app. Order TEST-1042 confirmed."
- **Trigger test, passed.** The trigger received a payload shaped as Whats360 webhook data and ran
  the workflow with status Success on 15 December 2026 at 11:43:49, which then sent the message
  "End-to-end test: Pabbly trigger to Whats360 action." through the action.
- Both tests ran on the Whats360 business number only. No other recipient was messaged.

## Repository layout

- `app-manifest.json` — the app definition. Start here.
- `docs/en/`, `docs/ar/` — one page per screen, in English and Arabic.
- `export/` — the sanitized app definition export and the record of what was checked.
- `docs/README.ar.md` — Arabic summary of the integration.
- `docs/images/` — screenshots of the trigger page and the action page in the app builder.
- `LICENSE` — MIT.

## Security

No tokens, passwords, phone numbers or connection ids belong in this repository. The Whats360 API
token lives in Pabbly's connection settings and in the Vault, never here. Treat any leaked token as
compromised and rotate it.

## License

MIT — see [LICENSE](LICENSE).
