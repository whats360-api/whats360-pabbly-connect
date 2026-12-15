# Action: Send WhatsApp Message

This page describes the **live** Whats360 Order Alerts app on Pabbly Connect:
<https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>

It documents that running app as it behaves today. It is not a separate copy of the app and not a
second version of it: there is one entity, the app in that link, and if anything here disagrees
with the app builder, the app builder is right.

## What the action does

Sends one WhatsApp text message from a Whats360 device to one chat.

| Setting | Value |
| --- | --- |
| Action event | Send WhatsApp Message |
| Method | `GET` |
| Endpoint | `https://whats360.live/api/v1/send-text` |
| Response type | `Simple (Default)` |
| Status | `Live` |
| Documentation link | <https://github.com/whats360-api/whats360-api-docs> |
| Important Help Text | Sends one message per run, to one recipient. Use Whats360 campaigns for bulk sending. The recipient accepts a phone number with country code or a full WhatsApp JID |

The endpoint and its parameters come from the Whats360 API reference
(<https://github.com/whats360-api/whats360-api-docs>, `api-reference.md`), not from guesswork.

## Parameters

| Parameter | Label in the app | Required | Help text |
| --- | --- | --- | --- |
| `instance_id` | Device ID | Yes | The Whats360 device that sends the message. |
| `jid` | Recipient (Phone Number or WhatsApp JID) | Yes | Accepts `2010XXXXXXX` or `2010XXXXXXX@s.whatsapp.net`. |
| `msg` | Message | Yes | The message text. Example mapping: `Order {{order_number}} is confirmed.` |

The `token` is not a visible action parameter: Pabbly adds it from the connection on every request.
See [Authentication and connection](authentication-connection.md).

## How to fill it in a workflow

1. Add the action to the workflow and pick the connection. If there is no connection yet, create one with the Whats360 API token.
2. `Device ID`: map it from the trigger's `instance_id`, or type the id of the device that should send.
3. `Recipient`: map the phone number from your source app, or type the number or JID. A number saved in the source as `2010XXXXXXX` works as it is; a JID works as `2010XXXXXXX@s.whatsapp.net`.
4. `Message`: type the text, or map fields into it. Example: `Order {{order_number}} is confirmed.`
5. Test the step. A successful run returns a Simple response from Whats360; the message arrives from the device in `Device ID`.

## Notes

- One message per run. For bulk sends, use a Whats360 campaign rather than looping the action.
- The text is sent as plain text. Formatting and templates are not applied by this action.
- Errors come back from Whats360 in the step's response; a wrong `instance_id` or an unpaired device is the usual cause of a failed send.
- No phone number, token or device id is stored in this repository. Test numbers appear here only as placeholders.

## Related pages

- Trigger: [New Incoming Message](trigger-new-incoming-message.md)
- Connection: [Authentication and connection](authentication-connection.md)
- App definition: [`app-manifest.json`](../../app-manifest.json)
