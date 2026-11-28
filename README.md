# Attendance Tracker

[![Build](https://github.com/animeshpthk/attendance_app/actions/workflows/release.yml/badge.svg)](https://github.com/animeshpthk/attendance_app/actions/workflows/release.yml)

A local-first Flutter app for tracking attendance per subject, stored on-device in SQLite through [Drift](https://drift.simonbinder.eu/).

## What it does

- Keeps a separate attendance record for every subject.
- Stores everything locally — no account, backend, or network required.
- Android release builds are produced by GitHub Actions and attached to GitHub Releases.

## Tech stack

`Flutter` `Dart` · Drift (SQLite) · Provider · GitHub Actions

## Getting started

```sh
flutter pub get
flutter run
```

Build an Android APK:

```sh
flutter build apk --release
```

## Project layout

```
lib/
  database/     Drift tables, queries and migrations
  models/       Data models
  screens/      App screens
  components/   Reusable widgets
  app.dart      App shell and navigation
  main.dart     Entry point
```

## Notes

A personal project (~900 lines of Dart) built to keep attendance tracking simple and fully offline.

## License

GPL-2.0 — see [LICENSE](LICENSE).
