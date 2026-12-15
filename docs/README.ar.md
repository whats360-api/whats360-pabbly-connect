# Whats360 Order Alerts على Pabbly Connect — ملخص عربي

تطبيق على Pabbly Connect بيبعت رسايل واتساب من جهاز Whats360، وبيبدأ الوركفلو أول ما توصل رسالة واتساب جديدة على الجهاز ده.

- صفحة التطبيق في بوابة Pabbly: <https://connect.pabbly.com/v2/dev/apps/IjU3NjUwNTZiMDYzNjA0MzM1MjZlIg_3D_3D_pc>
- الحالة: **Under Review** عند Pabbly، اتقدّم بتاريخ 15 ديسمبر 2026. التريجر والأكشن Live في البيلدر، والتطبيق لسه مش مدرج في سوق Pabbly.
- توثيق الـAPI: <https://github.com/whats360-api/whats360-api-docs>

## رابط المشاركة

<https://connect.pabbly.com/v2/dev/app/share/D0cENgVSAWIHTVU_VR5Uc1hMAQVTCQM_Bh8HFQQLUioHSQJ5AkMPZV0RVHZSAQBhXhdXPQZaDDAAFFJWUAYGdVZMCA1TTFUIVWZRFAFeDCYPbQRzBU4BOwdWVWZVHVRuWFcBJlMeA14GCAc4BB9SFAdeAnkCTA8_XR1UPFIdACpeF1dmBk0MNgAAUm5QGgZoVl0IbVNBVQhVZlEUAV4MJg9t>

الصلاحية: **Entire App + User** — اللي معاه الرابط يقدر يضيف التطبيق في الوركفلو بتاعه ويستخدمه، ومش يقدر يعدّل التطبيق من خلاله. الرابط شغال دلوقتي، قبل ما Pabbly توافق على النشر العام، فالتطبيق يفضل متاح حتى لو المراجعة ما انتهتش بإدراج. نفس الرابط والصلاحية مكتوبين بالتفصيل في [`share-link.md`](share-link.md).

الملخص ده بيوصف نفس الكيان الشغال على الرابط فوق. مفيش نسخة تانية من التطبيق.

## ابدأ من هنا

1. تعريف التطبيق: [`app-manifest.json`](../app-manifest.json) — الاسم والتصنيف والمصادقة والتريجر والأكشن والبارامترات والروابط.
2. صفحة لكل شاشة، عربي وإنجليزي:
   - التريجر، New Incoming Message — [عربي](ar/trigger-new-incoming-message.md) · [English](en/trigger-new-incoming-message.md)
   - الأكشن، Send WhatsApp Message — [عربي](ar/action-send-whatsapp-message.md) · [English](en/action-send-whatsapp-message.md)
   - المصادقة والاتصال — [عربي](ar/authentication-connection.md) · [English](en/authentication-connection.md)
3. تصدير تعريف التطبيق: [`export/whats360-order-alerts.pabbly-app.json`](../export/whats360-order-alerts.pabbly-app.json)، وفحص النضافة في [`export/SANITIZATION.md`](../export/SANITIZATION.md).

4. دليل الـPDF العربي — [`docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf`](Whats360-Order-Alerts-Pabbly-Guide-AR.pdf)، 18 صفحة بتغطي كل الشاشات وإعداداتها والتجارب.

## الملفات / Downloads

| الملف | اللينك المباشر |
| --- | --- |
| دليل PDF عربي، 18 صفحة | [جوه المستودع](Whats360-Order-Alerts-Pabbly-Guide-AR.pdf) · [تحميل مباشر raw](https://raw.githubusercontent.com/whats360-api/whats360-pabbly-connect/main/docs/Whats360-Order-Alerts-Pabbly-Guide-AR.pdf) |
| تصدير تعريف التطبيق، JSON | [جوه المستودع](../export/whats360-order-alerts.pabbly-app.json) · [تحميل مباشر raw](https://raw.githubusercontent.com/whats360-api/whats360-pabbly-connect/main/export/whats360-order-alerts.pabbly-app.json) |
| رابط المشاركة، Entire App + User | [مكتوب بالتفصيل في docs/share-link.md](share-link.md) · <https://connect.pabbly.com/v2/dev/app/share/D0cENgVSAWIHTVU_VR5Uc1hMAQVTCQM_Bh8HFQQLUioHSQJ5AkMPZV0RVHZSAQBhXhdXPQZaDDAAFFJWUAYGdVZMCA1TTFUIVWZRFAFeDCYPbQRzBU4BOwdWVWZVHVRuWFcBJlMeA14GCAc4BB9SFAdeAnkCTA8_XR1UPFIdACpeF1dmBk0MNgAAUm5QGgZoVl0IbVNBVQhVZlEUAV4MJg9t> |

الروابط المباشرة (raw) بترجّع الملف نفسه بايت ببايت، فتنفع تتبعت لأي حد محتاج الملف من غير ما يفتح جيت هب.

## المصادقة

المصادقة نوعها **Parameters**، وفيها بارامتر واحد بس: `token`. الـLabel «Token»، ومطلوب (Required)، وظاهر مش مخفي، ونص المساعدة بيوصّل المستخدم لصفحة Developers (API) في لوحة Whats360. Pabbly بيحفظ التوكن على الاتصال وبيبعت مع كل أكشن، والتوكن مش موجود في المستودع ده.

## التريجر: New Incoming Message

النوع `Webhooks Setup by Instructions (Highly Recommended)`، ونوع الرد `Simple (Default)`. المستخدم بيعمل ويب هوك خارجي في Whats360 ويختار حدث Incoming message ويحط رابط ويب هوك Pabbly، وبعدها كل رسالة واردة جديدة بتبدأ الوركفلو. الحقول اللي بتوصل: `phone` · `sender_name` · `message` · `message_id` · `chat_jid` · `timestamp` · `media_url` · `instance_id`.

## الأكشن: Send WhatsApp Message

`GET https://whats360.live/api/v1/send-text`، ونوع الرد `Simple`. البارامترات: `instance_id` (Device ID) · `jid` (رقم أو WhatsApp JID) · `msg` (نص الرسالة)، وكلها مطلوبة. التوكن بيضيفه Pabbly من الاتصال، مش بارامتر ظاهر. الـendpoint وبارامتراته مأخوذة من مرجع Whats360 API.

## الحالة والتجربة

- التريجر والأكشن بقوا **Live**. التطبيق نفسه لسه مش مدرج في السوق، والتقديم للمراجعة العامة جاري، ومعاه تجهيز حساب الاختبار الدائم اللي Pabbly بتطلبه.
- **تجربة الأكشن: نجحت.** الأكشن بعت رسالتين على رقم البيزنس بتاع Whats360 بنص: «Test from Pabbly - Whats360 Order Alerts app. Order TEST-1042 confirmed.»
- **تجربة التريجر: نجحت.** التريجر استقبل payload بشكل بيانات ويب هوك Whats360، ونفّذ الوركفلو بحالة Success بتاريخ 15 ديسمبر 2026 الساعة 11:43:49، وبعت رسالة «End-to-end test: Pabbly trigger to Whats360 action.» عن طريق الأكشن.
- التجربتين اتعملوا على رقم البيزنس بس، ومفيش رقم تاني اتبعتله.

## الصور

- `docs/images/trigger-new-incoming-message.png` — صفحة التريجر في البيلدر.
- `docs/images/action-send-whatsapp-message.png` — صفحة الأكشن في البيلدر.

## الأمان

مفيش أي توكن أو باسورد أو رقم في المستودع. التوكن مكانه إعدادات الاتصال في Pabbly، وأي توكن بيتسرّب بيتعامل معاه كمتسرّب ويتغير.

## الرخصة

MIT — التفاصيل في `LICENSE`.
