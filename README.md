# Reversa — Releases

Public download feed for **Reversa**, an offline Windows 10/11 utility that fixes text typed in the
wrong keyboard layout (Arabic <-> English) and switches the input language. It also includes a manual
flip hotkey (Ctrl twice by default) that can rewrite the last word or the whole current sentence.

Source code (private): <https://github.com/Team-Plumbers/reversa>

## Download

[Latest release](https://github.com/Team-Plumbers/reversa-releases/releases/latest)

| Asset | What it is |
|---|---|
| `Reversa-0.2.1-win-x64.zip` | Portable build: `Reversa.exe` + `data\` dictionaries + license files. **Recommended.** |
| `Reversa.exe` | The executable alone (needs a `data\` folder with `ar.fst` / `en.fst` next to it). |
| `*.sha256` | SHA-256 checksum of the matching file. |

Unzip the portable build anywhere and run `Reversa.exe`: the settings window opens and the program
keeps running in the tray after you close it. No installer and no admin rights are required.

## What's new in 0.2.1

- **Smaller, fully readable notifications:** the bottom-left toast stack uses a smaller font with
  tighter padding, and each card is measured with the same engine used for painting, so long messages
  are no longer cut off with an ellipsis.
- New `--toast-demo` command shows sample notifications for a few seconds (handy for checking the
  overlay style or after changing display scaling).

## What's new in 0.2.0

- **Flip scope:** the flip hotkey can rewrite only the last word (default) or the whole current
  sentence/typing run. Change it in the settings window or with `flip_scope` in `config.toml`.
- **Telegram-style notifications:** corrected/flip/no-text messages now appear as an animated stack in
  the **bottom-left** corner of the active screen (up to five, older ones slide up and fade out).
- Renamed to **Reversa** (previously "Auto-Reverse Typo Fixer"). Config, autostart entry and app-data
  folder migrate automatically from the old name.

## Notes

- Windows 10/11 x64, fully offline, no telemetry.
- Not code-signed yet: Windows SmartScreen may warn on the first run.
- The program starts with Windows only if you enable "Start with Windows" in the settings/tray menu.
- Dictionaries: FrequencyWords, CC-BY-SA-4.0 (see `data\LICENSE-DATA.md`). Source code: MIT.

---

## بالعربية

مستودع التنزيلات العام لبرنامج **Reversa**: أداة ويندوز تعمل دون إنترنت وتصحّح النص المكتوب بتخطيط
لوحة مفاتيح خاطئ (عربي <-> إنجليزي) ثم تبدّل لغة الإدخال، مع اختصار قلب يدوي (Ctrl مرتين افتراضيًا)
يمكنه قلب آخر كلمة أو الجملة الحالية كاملة.

- الكود المصدري (خاص): <https://github.com/Team-Plumbers/reversa>
- أحدث إصدار: <https://github.com/Team-Plumbers/reversa-releases/releases/latest>

نزّل `Reversa-0.2.1-win-x64.zip`، فك الضغط في أي مجلد، ثم شغّل `Reversa.exe`. لا يحتاج مثبّتًا ولا
صلاحيات مسؤول. البرنامج غير موقّع رقميًا بعد، لذا قد يعرض SmartScreen تحذيرًا عند أول تشغيل.

### الجديد في 0.2.1

- **إشعارات أصغر ونص كامل:** كومة الإشعارات في أسفل اليسار بخط أصغر وحشوة أضيق، وتُقاس كل بطاقة
  بنفس محرّك الرسم، فلا يُقتطع النص الطويل بعد الآن.
- أمر جديد `--toast-demo` يعرض إشعارات تجريبية لثوانٍ (لمعاينة المظهر أو بعد تغيير تكبير الشاشة).

### الجديد في 0.2.0

- **نطاق القلب:** يمكن للاختصار قلب آخر كلمة فقط (افتراضي) أو الجملة الحالية كاملة. يُضبط من نافذة
  الإعدادات أو عبر `flip_scope` في `config.toml`.
- **إشعارات بأسلوب Telegram:** رسائل التصحيح/القلب/عدم وجود نص تظهر الآن ككومة متحركة في **أسفل يسار**
  الشاشة النشطة (حتى خمسة، والأقدم يصعد ويتلاشى).
- تغيّر الاسم إلى **Reversa** (سابقًا "Auto-Reverse Typo Fixer")، مع ترحيل تلقائي للإعدادات ومدخل
  التشغيل ومجلد بيانات التطبيق.
