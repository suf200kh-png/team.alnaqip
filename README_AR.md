# تيم النقيب – TEAM AL-NAQIB

مشروع Flutter أولي لتطبيق حسابات السائقين مع Firebase للمزامنة بين خمسة أجهزة.

## الموجود في النسخة الأولية
- تسجيل دخول عبر Firebase Authentication.
- صلاحية مدير وسائق.
- تسجيل نفر/طلبية/معاملة/بنزين/مصروف/أخرى.
- احتساب أجرة النفر حسب العدد.
- مجموع السائق منذ آخر محاسبة.
- المدير يرى مجموع كل سائق ويغلق الحساب كمحاسبة مع الاحتفاظ بالسجلات.

## قبل التشغيل
1. ثبّت Flutter و Android Studio على كمبيوتر.
2. أنشئ مشروع Firebase باسم `team-alnaqib` وفعّل Authentication (Email/Password) وCloud Firestore.
3. ثبّت FlutterFire CLI ثم شغّل: `flutterfire configure` داخل مجلد المشروع؛ هذا ينشئ `lib/firebase_options.dart`.
4. عدّل `main.dart` واستبدل `Firebase.initializeApp()` بـ `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)` وأضف استيراد `firebase_options.dart`.
5. انشر قواعد `backend/firestore.rules` إلى Firestore.
6. أنشئ مستخدم المدير من Firebase Authentication، ثم أنشئ وثيقة `users/{UID}` فيها: `name: صاحب السيارة` و`role: admin`.
7. ينشئ المدير حسابات السائقين في Firebase Authentication، ثم وثائق `users/{UID}` لكل سائق مع `name` و`role: driver`.
8. شغّل `flutter pub get` ثم `flutter build apk --release`.

## ملاحظات مهمة
- هذه نسخة تأسيسية وليست APK جاهزاً للتثبيت؛ يلزم ربط مشروع Firebase الحقيقي وتوليد إعداداته وبناء APK على جهاز مجهز بـ Flutter/Android SDK.
- لا تضع كلمات مرور المستخدمين داخل التطبيق أو Firestore؛ تُدار عبر Firebase Authentication.
- أضف رقم/معرّف محاسبة ومراجعة سجل تدقيق قبل الاستخدام المالي الفعلي.
