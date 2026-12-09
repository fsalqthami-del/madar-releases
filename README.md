# برنامج مدار لويندوز — ملفات التنصيب

هذا المستودع لملفات تنصيب برنامج مدار لسطح المكتب (ويندوز 10 و11) فقط. **لا يحوي أي كود من منصة مدار.**

- رابط التحميل الثابت لآخر إصدار: https://github.com/fsalqthami-del/madar-releases/releases/latest/download/Madar-Setup.exe
- صفحة التحميل: https://madar.maghanim.sa/desktop/
- الدعم الفني: 920018360 تحويلة 406 — شركة مغانم الطبية

## القواعد
- المسموح فقط: هذا الملف، وملف النشر في `.github/workflows/release.yml`، ومجلد لكل إصدار `vX.Y.Z/` فيه أجزاء ملف التنصيب (`Madar-Setup-X.Y.Z.exe.partNN`، لأن حد GitHub للملف 100 م.ب) و`SHA256SUMS` و`latest.yml`.
- أي ملف آخر يُفشل الفحص ويمنع النشر.
- النشر: عند كل دفع إلى `main` يُجمع ملف التنصيب ويُطابَق مع بصمته SHA-256 ثم يُنشر إصداراً `vX.Y.Z` بملفات `Madar-Setup-X.Y.Z.exe` و`Madar-Setup.exe` و`latest.yml` (للتحديث التلقائي).
