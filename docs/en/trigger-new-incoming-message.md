# Trigger: New Incoming Message

This page describes the **live** Whats360 Order Alerts app on Pabbly Connect:
<https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>

It documents that running app as it behaves today. It is not a separate copy of the app and not a
second version of it: there is one entity, the app in that link, and if anything here disagrees
with the app builder, the app builder is right.

## What the trigger does

Starts the workflow whenever a new WhatsApp message arrives on a Whats360 device.

## Settings as they are set on the app

| Setting | Value |
| --- | --- |
| Trigger event | New Incoming Message |
| Type | `Webhooks Setup by Instructions (Highly Recommended)` |
| Response type | `Simple (Default)` |
| Description | Triggers when a new WhatsApp message is received on your Whats360 device. |
| Documentation link on the trigger | <https://github.com/whats360-api/whats360-webhooks> |
| Status | `Live` |
| Important Help Text | The webhook URL is unique to this workflow. If you change it in Whats360, this trigger stops receiving events. Whats360 sends these fields: phone, sender_name, message, message_id, chat_jid, timestamp, media_url, instance_id. |

## Setup steps the user sees

1. Open your Whats360 dashboard and go to Webhooks.
2. Create an outgoing webhook, or edit an existing one, and select the Incoming message event.
3. Copy the Pabbly Connect webhook URL shown above and paste it into the webhook URL field in Whats360.
4. Save the webhook. Whats360 now sends every new incoming message to this workflow.

The webhook URL belongs to the user's own workflow. Pabbly generates it, and it is never part of
this repository.

## Fields the trigger returns

| Field | What it holds |
| --- | --- |
| `phone` | The sender's phone number, as Whats360 reports it. |
| `sender_name` | The sender's saved WhatsApp name, when the device has one. |
| `message` | The message text. |
| `message_id` | Whats360's id for the message. |
| `chat_jid` | The WhatsApp JID of the chat the message came from. |
| `timestamp` | When Whats360 received the message. |
| `media_url` | Link to the attached media, for media messages. |
| `instance_id` | The Whats360 device that received the message. |

## Sample payload

Values below are placeholders, not real data:

```json
{
  "phone": "<PHONE_NUMBER>",
  "sender_name": "<SENDER_NAME>",
  "message": "<MESSAGE_TEXT>",
  "message_id": "<MESSAGE_ID>",
  "chat_jid": "<CHAT_JID>",
  "timestamp": "<TIMESTAMP>",
  "media_url": "<MEDIA_URL>",
  "instance_id": "<DEVICE_INSTANCE_ID>"
}
```

## Notes

- The trigger fires once per incoming message. Media messages still carry the text field, which may be empty.
- `instance_id` from the trigger is the same id the Send WhatsApp Message action expects as `Device ID`, so a reply can map it straight through.
- Keep the Whats360 webhook pointed at the URL Pabbly shows. If the workflow is recreated, the URL changes and the webhook has to be updated.

## Related pages

- Action: [Send WhatsApp Message](action-send-whatsapp-message.md)
- Connection: [Authentication and connection](authentication-connection.md)
- App definition: [`app-manifest.json`](../../app-manifest.json)
