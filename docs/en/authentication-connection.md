# Authentication and connection

This page describes the **live** Whats360 Order Alerts app on Pabbly Connect:
<https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>

It documents that running app as it behaves today. It is not a separate copy of the app and not a
second version of it: there is one entity, the app in that link, and if anything here disagrees
with the app builder, the app builder is right.

## How the app authenticates

| Setting | Value |
| --- | --- |
| Auth type | `Parameters` |
| Parameters | One: `token` |
| Label | `Token` |
| Required | Yes |
| Hidden | No (the value is visible while it is typed) |
| Parameter description | Enter your Whats360 API token. Open your Whats360 dashboard, go to Developers (API) and copy the token. |
| Help Text (shown with the connection screen) | Enter your Whats360 API token and your device ID. Find both in your Whats360 dashboard under Developers (API) at https://whats360.live/user |

Pabbly stores the token on the connection and sends it with every action request. The value is
never part of this repository and is never shown in the app definition export.

## Creating the connection

1. In Whats360, open the dashboard and go to Developers (API). Copy the API token of the account that owns the device.
2. In Pabbly Connect, open the app and create a new connection.
3. Paste the token into `Token` and save. Pabbly tests the connection and shows it as connected.
4. Use that connection in the workflow's Send WhatsApp Message action.

## What the connection does and does not carry

- It carries the account-level API token only. The device is chosen per action, in `Device ID`, not on the connection.
- A connection made with a token from one Whats360 account cannot send from a device of another account.
- Revoking or rotating the token in Whats360 breaks every workflow that uses the connection until the connection is updated with the new token.

## If the connection fails

| Symptom | Usual cause |
| --- | --- |
| The connection is refused while saving | The token is wrong, expired, or copied with a space at either end. |
| The action fails with an authorisation error | The token was rotated in Whats360 after the connection was created. Update the connection. |
| The action fails although the connection is fine | The `Device ID` does not belong to the token's account, or the device is not paired. |

## Where the secret lives

The token lives in Pabbly's connection settings and in the Vault entry named
`Whats360 API token (whats360user)`. It is not in this repository, not in any documentation page,
and not in the exported app definition.

## Related pages

- Trigger: [New Incoming Message](trigger-new-incoming-message.md)
- Action: [Send WhatsApp Message](action-send-whatsapp-message.md)
- App definition: [`app-manifest.json`](../../app-manifest.json)
