ملخص أخطاء التحليل (flutter analyze)

توليد: 06-Oct-2025

ملاحظة سريعة: قمت بتشغيل `flutter analyze` على جذر المشروع. هنا ملخص مُصنَّف حسب الملف مع عدد أوصاف الأخطاء ومكانها، مع اقتراحات سريعة للإصلاح.

مهم: هذا تقرير تحليلي ثابت (static analysis). هناك 408 نتائج (أخطاء/تحذيرات/ملاحظات). سأذكر الأخطاء الحرجة (error) مرتبة حسب الملفات الأكثر تكراراً ثم ملاحظات شائعة.

1) ملفات المحادثة (chat)
- `lib/presentation/pages/chat/chat_detail_page.dart`
  - أخطاء حرجة متكررة:
    - undefined getter 'timestamp' لـ type 'Message' (سطور: ~234, 238, 303)
    - undefined named parameter 'timestamp' و 'chatId' و 'createdAt' و 'status' (سطور: ~113, 117, 148, 152)
    - undefined getter 'textColor' في `AppTheme` (سطر ~297)
  - اقتراح إصلاح:
    - راجع تعريف كلاس `Message` في `lib/domain/entities` أو مكان تعريفه: أضف الحقل `timestamp` أو استخدم الحقل الحالي الصحيح (مثل `createdAt` أو `sentAt`).
    - راجع استدعاءات Constructors أو Widgets التي تمت معالجتها وتأكّد من أسماء المعاملات (named parameters) حسب التعريف الفعلي.
    - تحقق من `AppTheme` (core/themes أو مكان التعريف) وأضف getters مناسبة (`textColor`, `borderColor`, ...)

- `lib/presentation/pages/chat/chat_list_page.dart`
  - أخطاء حرجة متكررة:
    - missing_required_argument لـ 'participantIds', 'type', 'chatId', 'createdAt', 'status'
    - undefined named parameter 'timestamp', 'participants', 'unreadCount'
    - undefined getter 'unreadCount' في `Chat`
    - unchecked nullable accesses (مثلاً الوصول لـ `.timestamp` أو `.content` بدون فحص null)
  - اقتراح إصلاح:
    - افتح تعريف الـ Widget/Constructor المستخدم في هذا الملف وتحقق من المعاملات المطلوبة.
    - أضف null-safety checks (?. أو شرط null) أو عدّل توقيع الـ model ليعكس الحقول المطلوبة.

2) الصفحة الرئيسية (home)
- `lib/presentation/pages/home/home_page.dart`
  - أخطاء حرجة متكررة:
    - missing_required_argument و undefined_named_parameter لحقول 'descriptionAr', 'iconUrl', 'nameAr', 'icon', 'createdAt', 'updatedAt'
    - undefined getter 'icon' في `ServiceCategory` (سطر ~406)
    - unused imports (سطور: 4,7)
  - اقتراح إصلاح:
    - راجع بنية `ServiceCategory` وعمليات البناء (constructors). استعمل الأسماء الصحيحة للحقل أو حدث المصدر الذي يزوّد هذه القيم.
    - احذف imports غير المستخدمة.

3) صفحات الملف الشخصي (profile)
- `lib/presentation/pages/profile/service_provider_profile_page.dart`
  - أخطاء مشابهة: missing_required_argument على حقول متعلقة بالفئة (category) وعدم وجود named parameters مثل 'icon', 'createdAt', 'updatedAt'
  - اقتراح إصلاح: راجع نماذج البيانات المستخدمة لتمثيل الفئات وحدثها لتتطابق مع الاستخدام.

4) صفحات المشاريع (projects)
- `lib/presentation/pages/projects/create_project_page.dart` و `projects_page.dart`
  - أخطاء حرجة متكررة:
    - missing_required_argument لحقول عديدة (descriptionAr, iconUrl, nameAr, ...)
    - استخدام أنواع غير متوافقة (argument_type_not_assignable) مثل تمرير `String` لـ `ProjectLocation?` أو العكس.
    - undefined enum constant 'pending' في `ProjectStatus` (يبدو أن enum تغيّر أسماؤه أو القيم المتوقعة)
    - undefined getters (preferredDate, preferredTime, notes)
  - اقتراح إصلاح:
    - افتح تعريف `Project`, `ProjectLocation`, `ProjectStatus` وعدّل الاستخدامات لتتوافق مع التوقيع الحالي (أسماء الحقول والأنواع والقيم enum).

5) أخطاء عامة متفرقة
- Unused imports: عدة ملفات تعطي تحذيرات `unused_import` (مثال: home_page, splash_page)
- Asset directories missing: pubspec.yaml يعلن عن `assets/images/`, `assets/icons/`, `assets/animations/`, `assets/models/` لكنها غير موجودة فعلياً — أنشئ المجلدات أو أزل الإدخالات.
- Deprecated APIs: استخدام `.withOpacity()` متبوع بتوصية استخدام `.withValues()` في عدة مواقع.
- Prefer const constructors/literals: كثير من التنبيهات تشير لتحسينات بسيطة بإضافة const.
- Avoid print in production: ملفات اختبار وpages تحتوي `print` — استبدالها بـ logger أو إزالتها.
- Null-safety issues: "The property 'x' can't be unconditionally accessed because the receiver can be 'null'" — تحتاج لفحص null قبل الوصول.

خلاصة سريعة للخطوات القادمة (اقتراح عمل)
- الخطوة 1: فتح ملفات الـ models (domain/entities) التالية والتحقق من الحقول: `Message`, `Chat`, `ServiceCategory`, `Project`, `ProjectStatus`, `ProjectLocation`, `AppTheme`.
- الخطوة 2: تصحيح استدعاءات ال constructors واسماء المعاملات لتطابق التعريف.
- الخطوة 3: إصلاح null-safety (تحقّق من المتغيّرات null أو جعل الحقول non-nullable مع قيم افتراضية).
- الخطوة 4: إنشاء المجلدات الناقصة في `assets/` أو تعديل `pubspec.yaml` لإزالة الإشارات غير المستخدمة.
- الخطوة 5: إعادة تشغيل `flutter analyze` ثم `flutter test` وإصلاح أي أخطاء متبقية.

إذا أردت، أستطيع الآن:
- فتح ملفات النماذج (`lib/domain/entities/...`) لأتحقق من التوقيعات الدقيقة وأقدّم تغييرات تصحيحية محددة.
- أو أن أبدأ بإصلاح مجموعة من الأخطاء الأكثر تكراراً (مثل إضافة `timestamp` إلى `Message` أو تعديل استدعاءات الأماكن التي تستخدمه).

اختر: "راجع الـ models" أو "ابدأ بإصلاح chat pages" أو "أصدر تقرير كامل مع المواقع التفصيلية" وسأتابع التنفيذ.
