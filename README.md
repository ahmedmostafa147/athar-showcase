![Athar](docs/banner.jpg)

# Athar (أثر) — a daily Islamic companion app

Athar is a Flutter app for daily worship: the Mushaf, prayer times and adhan, azkar, hadith, a library, and a daily tracker. No accounts, no servers, no ads. It is published on Google Play.

**Google Play:** https://play.google.com/store/apps/details?id=com.ahmedmostafa.athar · **Website:** https://ahmedmostafa147.github.io/athar-web/

![Athar](docs/mockup.png)

## What it does

- **Mushaf:** the full Quran in the printed-Mushaf layout. Each page's font (604 files) downloads on demand and is cached on the device, so the install stays small.
- **Recitation check (on-device speech recognition):** the user recites, and a Whisper model running on the phone through whisper.cpp checks the words against the page. The model (a community Whisper-base Arabic Quran model, about 80 MB, 8-bit) downloads once and is checked with SHA-256. Nothing is sent to a server.
- **"Ask Athar":** offline question search over every ayah and its tafsir, using BM25 ranking with Arabic text normalisation. A guard sends fatwa-style questions to scholars instead of answering them.
- **Prayer times and adhan:** calculated on the device from location, with reliable alarms and a qibla compass.
- **Home screen widgets**, reminders, tasbeeh, a khatma and memorisation tracker.

## Engineering

- Flutter, Clean Architecture per feature (data / domain / presentation), Cubit (flutter_bloc), get_it, go_router.
- 29 features, about 780 Dart files.
- **185 test files** (unit and widget tests), run with `flutter test`.
- Over-the-air patches with Shorebird; releases go through Google Play.
- A local Dart package (`packages/qcf_quran_plus`) for Mushaf rendering.

## Source code

The source code is private because the app is licensed commercially. I'm happy to walk through the code, architecture and tests in an interview.

## My role

I designed, built and published the app on my own, and I handle user feedback and releases.

---

تطبيق أثر: رفيقك الروحي اليومي. المصحف، مواقيت الصلاة والأذان، الأذكار، الأحاديث، والمكتبة، بدون حسابات ولا إعلانات.
