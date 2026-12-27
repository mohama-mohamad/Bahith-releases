<p align="center"><img src="images/icon.png" width="128" alt="Bahith"></p>

# Bahith — باحث

**Fast file search for Windows that understands Arabic. Press `Alt+Space`, type, done.**

[![Latest release](https://img.shields.io/github/v/release/mohama-mohamad/Bahith-releases?label=latest%20release&color=0089A7)](https://github.com/mohama-mohamad/Bahith-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0C223E)](#requirements)
[![Developer](https://img.shields.io/badge/developer-Mohamad%20Mohamad-00C8E6)](https://www.mmouhamad.com/)

### [⬇ Download Bahith for Windows](https://github.com/mohama-mohamad/Bahith-releases/releases/latest/download/Bahith-Setup.exe)

This repository hosts only the **ready-to-run application** for download. It is not the source
code repository — the project itself is developed privately and does not live here.

---

## Why it exists

Windows search often misses Arabic files: a hamza, a taa marbuta or a diacritic typed differently is
enough. Bahith folds those differences, so `مدرسه` finds `مَدْرَسَة`, and it answers as you type.

## Screenshots

*The screenshots use sample files. The interface follows the language of Windows: English or Arabic.*

### English

| Search | Inside files |
|:---:|:---:|
| ![Search](images/search.png) | ![Inside files](images/content.png) |

| PDF preview | Recent searches |
|:---:|:---:|
| ![PDF preview](images/pdf.png) | ![Recent searches](images/home.png) |

<p align="center"><img src="images/settings.png" width="49%" alt="Settings"></p>

### العربية

| البحث | معاينة PDF |
|:---:|:---:|
| ![البحث](images/ar-search.png) | ![معاينة PDF](images/ar-pdf.png) |

| عمليات البحث السابقة | الإعدادات |
|:---:|:---:|
| ![عمليات البحث السابقة](images/ar-home.png) | ![الإعدادات](images/ar-settings.png) |

## Features

- **Instant search** of files, folders, apps and Windows settings.
- **Arabic-aware** — ignores diacritics and letter variants, and fixes text typed with the wrong keyboard layout.
- **Inside files** — PDF, Office and text files, including Windows-1256 encoded ones.
- **Filters** — `ext:pdf`, `size:>10mb`, `date:week`, `path:Downloads`, `-word`, `"exact phrase"`, `*.mp4`.
- **Instant indexing service** (optional) — picks up changes made while Bahith was closed, from the NTFS journal.
- **Sort** by best match, newest or largest (`Ctrl+S`); open a result with `Ctrl+1`…`Ctrl+9`.
- **PDF preview** — shows the page holding your words, highlighted.
- **Search history** — recent searches on the home screen; `Alt+↑` / `Alt+↓` steps through them.
- **Preview**, calculator, pinned items (`Ctrl+D`) and quick commands (lock, sleep, restart, shut down).
- **Clipboard history** — off until you turn it on; stored encrypted on your computer.
- **Signed automatic updates**, installed silently.
- **English and Arabic** interface; follows the language of Windows.
- **No account, no ads, no telemetry.** The index stays on your computer. The network is used only to
  check for updates, and when you choose to search the web.

## Download and install

Download **[Bahith-Setup.exe](https://github.com/mohama-mohamad/Bahith-releases/releases/latest/download/Bahith-Setup.exe)** and run it.
It installs for the current user only, so no administrator rights are needed. Only the optional instant
indexing service (Settings) asks for them: it runs as a Windows service, turns on the NTFS change journal
on drives that have none, and tells the app only about folders you are allowed to open.

## Requirements

Windows 10 or 11, 64-bit.

## Good to know

- The application is not code-signed with a commercial certificate, so Windows SmartScreen may warn on first run.
- The first indexing can take a few minutes; your own files are indexed first.
- Scanned PDFs contain pictures of text and cannot be searched inside.

---

<div dir="rtl">

## العربية

**بحث سريع في ملفات ويندوز يفهم العربية. اضغط `Alt+Space` واكتب.**

- بحث فوري في الملفات والمجلدات والتطبيقات وإعدادات ويندوز.
- يتجاهل التشكيل والهمزات والتاء المربوطة، ويصحّح الكتابة بلغة لوحة المفاتيح الخطأ.
- بحث داخل ملفات PDF وOffice والنصوص.
- خدمة فهرسة فورية اختيارية تلتقط التغييرات التي تمت والبرنامج مغلق (تحتاج موافقة المدير).
- ترتيب النتائج حسب الأنسب أو الأحدث أو الأكبر، وفتحها بالأرقام.
- معاينة صفحة PDF مع تظليل الكلمة، وسجل لعمليات البحث.
- معاينة، وحاسبة، ومفضلة، وأوامر سريعة، وسجل للحافظة (معطّل افتراضياً ومشفّر).
- بلا حساب ولا إعلانات ولا جمع بيانات، والفهرس يبقى على جهازك.
- تحديثات موقّعة تُثبَّت تلقائياً وبصمت.

**[تنزيل البرنامج لويندوز](https://github.com/mohama-mohamad/Bahith-releases/releases/latest/download/Bahith-Setup.exe)**

</div>

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
