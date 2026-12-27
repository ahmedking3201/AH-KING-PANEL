# لوحة AH KING VPN — نسخة جاهزة للربط

## ما الذي توفره؟
- تسجيل دخول عبر Firebase Authentication (بريد وكلمة مرور).
- إضافة/عرض/حذف السيرفرات في Firestore.
- رفع APK من الهاتف إلى Firebase Storage ونشر بيانات آخر إصدار في `app/latest`.
- إعداد وضع الصيانة ورسالة الإعلان في `app/settings`.

## مهم قبل النشر
هذه اللوحة لا تعمل فعلياً قبل ربط مشروع Firebase. لا توجد كلمات مرور أو مفاتيح سرية مضمّنة.

1. أنشئ مشروعاً في Firebase Console. أضف Web App وانسخ إعدادات Firebase إلى `firebaseConfig` داخل `index.html` بدل قيم `PUT_...`.
2. فعّل Authentication ثم Email/Password وأنشئ حساب المدير.
3. انسخ UID لحساب المدير من Authentication وضعه مكان `REPLACE_WITH_ADMIN_UID` في `firestore.rules` و`storage.rules`.
4. أنشئ Firestore Database وStorage، ثم انشر ملفي القواعد.
5. ارفع `index.html` إلى جذر فرع `main` في مستودع اللوحة، واجعل GitHub Pages ينشر من `main / (root)`.

## بيانات التطبيق التي يقرأها تطبيق VPN
- `servers` collection: المستندات تحتوي `name`, `type`, `config`, `enabled`.
- `app/latest`: يحتوي `version`, `notes`, `apkUrl`, `fileName`, `fileSize`, `publishedAt`, `mandatory`.
- `app/settings`: يحتوي `maintenance`, `announcement`.

## ملاحظات أمان وتشغيل
- قواعد Firestore تسمح بقراءة بيانات السيرفرات والتحديثات دون تسجيل دخول حتى يستطيع التطبيق جلبها، والكتابة محصورة بـ UID المدير. أكواد السيرفرات ستكون قابلة للقراءة من أي عميل يستطيع الوصول للمشروع؛ لا تستخدم هذا التصميم إذا كانت إعدادات السيرفر سرية وتريد إخفاءها عن المستخدمين.
- رابط APK الناتج قابل للتنزيل لمن يملكه. لا تضع ملفات توقيع Android أو كلمات مرورها في GitHub أو Firebase.
- لا يمكن للوحة وحدها تحديث تطبيق Android تلقائياً؛ يجب تعديل مشروع التطبيق ليقرأ `app/latest` ويعرض التحديث. Android سيطلب موافقة المستخدم للتثبيت.
- GitHub Pages يستضيف الواجهة فقط، وFirebase هو الذي ينفذ تسجيل الدخول والتخزين وقاعدة البيانات. قد تُطبق حدود استخدام أو تكاليف حسب خطة Firebase والاستخدام.
