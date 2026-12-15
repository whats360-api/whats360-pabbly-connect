# الأكشن: Send WhatsApp Message

الصفحة دي بتوصف تطبيق **Whats360 Order Alerts** الشغال على Pabbly Connect:
<https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>

بتوصف الكيان الشغال نفسه زي ما هو النهاردة. مفيش نسخة تانية من التطبيق ولا نسخة منفصلة عن
الكيان: فيه كيان واحد، وهو التطبيق اللي على الرابط فوق، ولو حصل اختلاف بين الكلام هنا وبين
البيلدر، البيلدر هو الصح.

## الأكشن بيعمل إيه

بيبعت رسالة واتساب نصية واحدة من جهاز Whats360 لشات واحد.

| الإعداد | القيمة |
| --- | --- |
| حدث الأكشن | Send WhatsApp Message |
| الطريقة | `GET` |
| الـendpoint | `https://whats360.live/api/v1/send-text` |
| نوع الرد | `Simple (Default)` |
| الحالة | `Live` |
| رابط التوثيق | <https://github.com/whats360-api/whats360-api-docs> |
| Important Help Text | Sends one message per run, to one recipient. Use Whats360 campaigns for bulk sending. The recipient accepts a phone number with country code or a full WhatsApp JID |

الـendpoint وبارامتراته مأخوذة من مرجع Whats360 API
(<https://github.com/whats360-api/whats360-api-docs>، ملف `api-reference.md`)، مش مخترعة.

## البارامترات

| البارامتر | الـLabel في التطبيق | مطلوب | نص المساعدة |
| --- | --- | --- | --- |
| `instance_id` | Device ID | أيوه | الجهاز اللي بيبعت الرسالة. |
| `jid` | Recipient (Phone Number or WhatsApp JID) | أيوه | بيقبل `2010XXXXXXX` أو `2010XXXXXXX@s.whatsapp.net`. |
| `msg` | Message | أيوه | نص الرسالة. مثال mapping: `Order {{order_number}} is confirmed.` |

الـ`token` مش بارامتر ظاهر في الأكشن: Pabbly بيضيفه من الاتصال في كل طلب.
التفاصيل في [المصادقة والاتصال](authentication-connection.md).

## إزاي تملأه في الوركفلو

1. ضيف الأكشن للوركفلو واختار الاتصال. لو مفيش اتصال، اعمل واحد بتوكن Whats360 API.
2. `Device ID`: اعمله mapping من `instance_id` اللي جاي من التريجر، أو اكتب id الجهاز اللي هيبعت.
3. `Recipient`: اعمله mapping من رقم الموبايل بتاع التطبيق اللي بيبعت، أو اكتب الرقم أو الـJID. الرقم لو محفوظ `2010XXXXXXX` ينفع زي ما هو، والـJID ينفع `2010XXXXXXX@s.whatsapp.net`.
4. `Message`: اكتب النص، أو اعمله mapping من حقول. مثال: `Order {{order_number}} is confirmed.`
5. جرّب الخطوة. لو نجحت، Whats360 بيرجّع رد Simple، والرسالة بتوصل من الجهاز اللي في `Device ID`.

## ملاحظات

- رسالة واحدة في كل تشغيل. للإرسال الجماعي استخدم حملة من Whats360 بدل ما تلف على الأكشن.
- النص بيتبعت كنص عادي. الأكشن مش بيطبّق تنسيق ولا قوالب.
- الأخطاء بترجع من Whats360 في رد الخطوة؛ الغلط في `instance_id` أو جهاز مش متصل هو السبب المعتاد لفشل الإرسال.
- مفيش رقم ولا توكن ولا device id محفوظ في المستودع ده. أرقام التجربة مكتوبة هنا كبدائل بس.

## صفحات ليها علاقة

- التريجر: [New Incoming Message](trigger-new-incoming-message.md)
- الاتصال: [المصادقة والاتصال](authentication-connection.md)
- تعريف التطبيق: [`app-manifest.json`](../../app-manifest.json)
