# Personal Fitness App

A cross-platform **Flutter** training application designed for 5K and half-marathon preparation, workout logging, pacing analytics, and outdoor GPS run tracking.

## Features

- **Structured Training Plans**: JSON-backed workout and running plans (`assets/plan.json`, `assets/workouts.json`) with adaptive plan adjustment rules (`lib/domain/rules/`).
- **GPS Run Tracking & Maps**: Live distance/pace tracking via `geolocator` and interactive route maps via `flutter_map` + `latlong2`.
- **Progress Charts & Analytics**: Visual performance trends powered by `fl_chart`.
- **Offline-First Storage**: Local persistence using `sqflite` (and `sqflite_common_ffi_web` on Web).
- **Notifications & Export**: Scheduled workout reminders (`flutter_local_notifications`) and workout export/sharing (`share_plus`, `file_picker`).

## Tech Stack

- **Framework**: Flutter (Dart SDK `^3.13.5`)
- **State Management**: Riverpod (`flutter_riverpod`)
- **Storage**: SQLite (`sqflite`)
- **Visualization & Maps**: `fl_chart`, `flutter_map`, `geolocator`

## Prerequisites

- **Flutter SDK** (Dart `^3.13.5`)
- Platform tooling for your target (Android Studio / Xcode / Chrome / Windows or Linux desktop)

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/personal-fitness-app.git
cd personal-fitness-app

# 2. Fetch Flutter dependencies
flutter pub get

# 3. Run on a connected device or emulator
flutter run

# 4. Run automated unit and widget tests
flutter test
```

## Project Structure

```text
├── assets/              # Bundled training plan & workout templates (plan.json, workouts.json)
├── lib/
│   ├── core/            # Services, theme, and utilities
│   ├── data/            # Datasources and persistence models
│   ├── domain/          # Domain models and training plan rules
│   ├── presentation/    # Riverpod providers and UI screens
│   └── main.dart        # Application entrypoint
└── test/                # Domain rules, pacing, plan adjuster, and widget tests
```
