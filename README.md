# Whats360 Order Alerts — Pabbly Connect app

A Pabbly Connect app that sends WhatsApp messages from a Whats360 device, and starts a workflow
whenever a new WhatsApp message arrives on that device.

- Live app on Pabbly Connect: <https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>
- Status: **Under Review** with Pabbly, submitted on 15 December 2026. The trigger and the action are
  Live in the app builder; the app is not listed in the marketplace yet.
- Whats360 API reference: <https://github.com/whats360-api/whats360-api-docs>
- Whats360 webhooks reference: <https://github.com/whats360-api/whats360-webhooks>

## Share link

<https://connect.pabbly.com/v2/dev/app/share/D0cENgVSAWIHTVU_VR5Uc1hMAQVTCQM_Bh8HFQQLUioHSQJ5AkMPZV0RVHZSAQBhXhdXPQZaDDAAFFJWUAYGdVZMCA1TTFUIVWZRFAFeDCYPbQRzBU4BOwdWVWZVHVRuWFcBJlMeA14GCAc4BB9SFAdeAnkCTA8_XR1UPFIdACpeF1dmBk0MNgAAUm5QGgZoVl0IbVNBVQhVZlEUAV4MJg9t>

Permission: **Entire App + User**. Anyone who has this link can add the app to their own workflow
and use it; nobody can edit the app through it. It works now, before Pabbly approves the public
listing, so the app stays reachable even if the review does not end in a listing. The same link, with
its permission written out, is in [`docs/share-link.md`](docs/share-link.md).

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
4. **The Arabic PDF guide** — [`docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf`](docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf),
   18 pages covering every screen, its settings and the tests.

The Arabic summary of the integration is still in [`docs/README.ar.md`](docs/README.ar.md).

## Downloads

| File | Direct link |
| --- | --- |
| Arabic PDF guide, 18 pages | [In the repository](docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf) · [raw download](https://raw.githubusercontent.com/whats360-api/whats360-pabbly-connect/main/docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf) |
| App definition export, JSON | [In the repository](export/whats360-order-alerts.pabbly-app.json) · [raw download](https://raw.githubusercontent.com/whats360-api/whats360-pabbly-connect/main/export/whats360-order-alerts.pabbly-app.json) |
| Share link, Entire App + User | [Written out in docs/share-link.md](docs/share-link.md) · <https://connect.pabbly.com/v2/dev/app/share/D0cENgVSAWIHTVU_VR5Uc1hMAQVTCQM_Bh8HFQQLUioHSQJ5AkMPZV0RVHZSAQBhXhdXPQZaDDAAFFJWUAYGdVZMCA1TTFUIVWZRFAFeDCYPbQRzBU4BOwdWVWZVHVRuWFcBJlMeA14GCAc4BB9SFAdeAnkCTA8_XR1UPFIdACpeF1dmBk0MNgAAUm5QGgZoVl0IbVNBVQhVZlEUAV4MJg9t> |

The raw links serve the file bytes directly, so they can be handed to anyone who needs the file
without opening GitHub.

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
