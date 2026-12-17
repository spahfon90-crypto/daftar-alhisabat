تعليمات اعتماد الأيقونة في التطبيق:

تم تضمين الأيقونة المرفقة داخل ملف index.html، كما تم إرفاق ملفات الأيقونة الجاهزة:
- app-icon.png (مقاس 512x512)
- icon-192.png (مقاس 192x192)

إذا كنت تبني تطبيق أندرويد عبر Capacitor أو GitHub Actions:
1. استبدل ملفات أيقونة التطبيق في مجلدات mipmap (مثل ic_launcher.png و ic_launcher_round.png) بصورة app-icon.png / icon-192.png.
2. نفّذ مزامنة وبناء المشروع (npx cap sync android ثم gradle assembleDebug أو عبر workflow في GitHub Actions) لتظهر الأيقونة الجديدة على شاشة الجوال.
