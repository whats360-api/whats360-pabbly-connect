# Whats360 Order Alerts على Pabbly Connect — ملخص عربي

تطبيق على Pabbly Connect بيبعت رسايل واتساب من جهاز Whats360، وبيبدأ الوركفلو أول ما توصل رسالة واتساب جديدة على الجهاز ده.

- صفحة التطبيق في بوابة Pabbly: https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc
- حساب Pabbly: `info@whats360.live`
- الحالة: **Live** — التريجر والأكشن بقوا Live في البيلدر. التطبيق لسه مش مدرج في سوق Pabbly، والتقديم للمراجعة العامة جاري.
- توثيق الـAPI: https://github.com/whats360-api/whats360-api-docs

## المصادقة

المصادقة نوعها **Parameters**، وفيها بارامتر واحد بس: `token`.

- الـLabel: «Token»، ومطلوب (Required)، وظاهر مش مخفي.
- الوصف اللي بيظهر للمستخدم: «Enter your Whats360 API token. Open your Whats360 dashboard, go to Developers (API) and copy the token.»
- Pabbly بيحفظ التوكن على الاتصال وبيبعت مع كل أكشن. التوكن مش موجود في المستودع ده.

## التريجر: New Incoming Message

- النوع: `Webhooks Setup by Instructions (Highly Recommended)`
- نوع الرد: `Simple (Default)`
- الوصف: «Triggers when a new WhatsApp message is received on your Whats360 device.»
- رابط التوثيق على التريجر: https://github.com/whats360-api/whats360-webhooks

خطوات الإعداد اللي المستخدم بيشوفها:

1. افتح لوحة Whats360 وروح على Webhooks.
2. اعمل webhook خارجي، أو عدّل واحد موجود، واختار حدث Incoming message.
3. انسخ رابط ويب هوك Pabbly اللي ظاهر فوق، والصقه في خانة رابط الويب هوك في Whats360.
4. احفظ الويب هوك. Whats360 بقى بيبعت كل رسالة واردة جديدة على الوركفلو ده.

الحقول اللي Whats360 بيبعتها: `phone` · `sender_name` · `message` · `message_id` · `chat_jid` · `timestamp` · `media_url` · `instance_id`

## الأكشن: Send WhatsApp Message

- الطريقة: `GET`
- الـendpoint: `https://whats360.live/api/v1/send-text`
- نوع الرد: `Simple`
- التوكن بيضيفه Pabbly من الاتصال، مش بارامتر ظاهر.

| البارامتر | الـLabel | ملاحظات |
| --- | --- | --- |
| `instance_id` | Device ID | الجهاز اللي بيبعت الرسالة. مطلوب. |
| `jid` | Recipient (Phone Number or WhatsApp JID) | بيقبل `201030741766` أو `201030741766@s.whatsapp.net`. مطلوب. |
| `msg` | Message | نص الرسالة. مثال mapping: `Order {{order_number}} is confirmed.` مطلوب. |

الـendpoint وبارامتراته مأخوذة من مرجع Whats360 API (`whats360-api-docs`، ملف `api-reference.md`).

## الحالة والتجربة

- التريجر والأكشن بقوا **Live**. التطبيق نفسه لسه مش مدرج في السوق، والتقديم للمراجعة العامة جاري، ومعاه تجهيز حساب الاختبار الدائم اللي Pabbly بتطلبه.
- **تجربة الأكشن: نجحت.** الأكشن بعت رسالتين على `+201030741766` (رقم البيزنس)، نصهم: «Test from Pabbly - Whats360 Order Alerts app. Order TEST-1042 confirmed.»
- **تجربة التريجر: نجحت.** التريجر استقبل payload بشكل بيانات ويب هوك Whats360، ونفّذ الوركفلو بحالة Success بتاريخ 15 ديسمبر 2026 الساعة 11:43:49، وبعت رسالة «End-to-end test: Pabbly trigger to Whats360 action.» عن طريق الأكشن.
- التجربتين اتعملوا على رقم البيزنس `+201030741766` بس، ومفيش رقم تاني اتبعتله.

## الصور

- `docs/images/trigger-new-incoming-message.png` — صفحة التريجر في البيلدر.
- `docs/images/action-send-whatsapp-message.png` — صفحة الأكشن في البيلدر.

## الأمان

مفيش أي توكن أو باسورد أو بيانات اعتماد في المستودع. التوكن مكانه إعدادات الاتصال في Pabbly، وأي توكن بيتسرّب بيتعامل معاه كمتسرّب ويتغير.

## الرخصة

MIT — التفاصيل في `LICENSE`.
