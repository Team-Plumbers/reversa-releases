# Auto-Reverse Typo Fixer — Releases

Public download feed for **Auto-Reverse Typo Fixer**, an offline Windows 10/11 utility that fixes
text typed in the wrong keyboard layout (Arabic <-> English) and switches the input language. It also
includes a manual flip hotkey (Ctrl twice by default).

Source code (private): <https://github.com/Team-Plumbers/auto-reverse-typo-fixer>

## Download

[Latest release](https://github.com/Team-Plumbers/auto-reverse-typo-fixer-releases/releases/latest)

| Asset | What it is |
|---|---|
| `arf-win-0.1.1-win-x64.zip` | Portable build: `arf-win.exe` + `data\` dictionaries + license files. **Recommended.** |
| `arf-win.exe` | The executable alone (needs a `data\` folder with `ar.fst` / `en.fst` next to it). |
| `*.sha256` | SHA-256 checksum of the matching file. |

Unzip the portable build anywhere and run `arf-win.exe`: the settings window opens and the program
keeps running in the tray after you close it. No installer and no admin rights are required.

## Notes

- Windows 10/11 x64, fully offline, no telemetry.
- Not code-signed yet: Windows SmartScreen may warn on the first run.
- The program starts with Windows only if you enable "Start with Windows" in the settings/tray menu.
- Dictionaries: FrequencyWords, CC-BY-SA-4.0 (see `data\LICENSE-DATA.md`). Source code: MIT.

---

## بالعربية

مستودع التنزيلات العام لبرنامج **Auto-Reverse Typo Fixer**: أداة ويندوز تعمل دون إنترنت وتصحّح
النص المكتوب بتخطيط لوحة مفاتيح خاطئ (عربي <-> إنجليزي) ثم تبدّل لغة الإدخال، مع اختصار قلب يدوي
(Ctrl مرتين افتراضيًا).

- الكود المصدري (خاص): <https://github.com/Team-Plumbers/auto-reverse-typo-fixer>
- أحدث إصدار: <https://github.com/Team-Plumbers/auto-reverse-typo-fixer-releases/releases/latest>

نزّل `arf-win-0.1.1-win-x64.zip`، فك الضغط في أي مجلد، ثم شغّل `arf-win.exe`. لا يحتاج مثبّتًا ولا
صلاحيات مسؤول. البرنامج غير موقّع رقميًا بعد، لذا قد يعرض SmartScreen تحذيرًا عند أول تشغيل.
