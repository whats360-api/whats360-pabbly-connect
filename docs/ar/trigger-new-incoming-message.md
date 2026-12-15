# التريجر: New Incoming Message

الصفحة دي بتوصف تطبيق **Whats360 Order Alerts** الشغال على Pabbly Connect:
<https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>

بتوصف الكيان الشغال نفسه زي ما هو النهاردة. مفيش نسخة تانية من التطبيق ولا نسخة منفصلة عن
الكيان: فيه كيان واحد، وهو التطبيق اللي على الرابط فوق، ولو حصل اختلاف بين الكلام هنا وبين
البيلدر، البيلدر هو الصح.

## التريجر بيعمل إيه

بيبدأ الوركفلو أول ما توصل رسالة واتساب جديدة على جهاز Whats360.

## الإعدادات زي ما هي متسجلة على التطبيق

| الإعداد | القيمة |
| --- | --- |
| حدث التريجر | New Incoming Message |
| النوع | `Webhooks Setup by Instructions (Highly Recommended)` |
| نوع الرد | `Simple (Default)` |
| الوصف | Triggers when a new WhatsApp message is received on your Whats360 device. |
| رابط التوثيق على التريجر | <https://github.com/whats360-api/whats360-webhooks> |
| الحالة | `Live` |
| Important Help Text | The webhook URL is unique to this workflow. If you change it in Whats360, this trigger stops receiving events. Whats360 sends these fields: phone, sender_name, message, message_id, chat_jid, timestamp, media_url, instance_id. |

## خطوات الإعداد اللي المستخدم بيشوفها

1. افتح لوحة Whats360 وروح على Webhooks.
2. اعمل webhook خارجي، أو عدّل واحد موجود، واختار حدث Incoming message.
3. انسخ رابط ويب هوك Pabbly اللي ظاهر فوق، والصقه في خانة رابط الويب هوك في Whats360.
4. احفظ الويب هوك. Whats360 بقى بيبعت كل رسالة واردة جديدة على الوركفلو ده.

رابط الويب هوك بتاع وركفلو المستخدم نفسه، Pabbly بتولّده، ومش موجود في المستودع ده.

## الحقول اللي التريجر بيرجّعها

| الحقل | بيحمل إيه |
| --- | --- |
| `phone` | رقم المرسل زي ما Whats360 بيبعته. |
| `sender_name` | اسم المرسل المحفوظ في واتساب، لو الجهاز عنده اسم. |
| `message` | نص الرسالة. |
| `message_id` | معرّف الرسالة عند Whats360. |
| `chat_jid` | الـJID بتاع الشات اللي جت منه الرسالة. |
| `timestamp` | وقت وصول الرسالة عند Whats360. |
| `media_url` | رابط المرفق، لو الرسالة فيها ميديا. |
| `instance_id` | جهاز Whats360 اللي استقبل الرسالة. |

## نموذج للـpayload

القيم اللي تحت بدائل، مش بيانات حقيقية:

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

## ملاحظات

- التريجر بيشتغل مرة لكل رسالة واردة. رسايل الميديا بتيجي كمان، وحقل النص فيها ممكن يبقى فاضي.
- `instance_id` اللي جاي من التريجر هو نفسه اللي أكشن Send WhatsApp Message بياخده في `Device ID`، فالرد ينفع يتماب عليه على طول.
- خلّي ويب هوك Whats360 على الرابط اللي Pabbly بتعرضه. لو الوركفلو اتعمل من جديد، الرابط بيتغيّر والويب هوك لازم يتحدّث.

## صفحات ليها علاقة

- الأكشن: [Send WhatsApp Message](action-send-whatsapp-message.md)
- الاتصال: [المصادقة والاتصال](authentication-connection.md)
- تعريف التطبيق: [`app-manifest.json`](../../app-manifest.json)
