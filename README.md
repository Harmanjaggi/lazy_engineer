# Lazy Engineer — Engineering Student & Career Resource App

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-2.17%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![BLoC](https://img.shields.io/badge/State-Flutter%20BLoC-blue?style=for-the-badge)](https://bloclibrary.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Core-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)

A cross-platform Flutter application designed as an all-in-one academic and career hub for engineering students—bringing together study notes, textbooks, previous-year question papers, in-app PDF viewing, file uploads/downloads, and job listings inside a modular, feature-first architecture.

---

## Key Features

- **Study Resources:** Dedicated modules for browsing and managing **Notes** (`features/notes`), **Books** (`features/books`), and **Question Papers** (`features/papers`).
- **Job & Career Portal:** Job discovery and filtering (`features/jobs`) with experience-level and job-type views.
- **File & PDF Handling:** Upload/download workflows (`features/upload`, `features/download`, `features/file`) with `file_picker`, `pdf_image_renderer`, and `open_app_file`.
- **Authentication & Profile Management:** User onboarding, authentication (`features/auth`), account settings (`features/account`, `features/profile`, `features/settings`), and custom form validation.
- **Offline Caching & Typed Networking:** Local persistence via **Hive** & `shared_preferences`, paired with **Dio + Retrofit** typed REST clients and `pretty_dio_logger`.

---

## Architecture & Project Structure

Built with a **Feature-First Architecture** and **BLoC** state management (`AppBlocObserver` for centralized transition/error logging):

```text
lib/
├── assets/          # Icons, images, Lottie animations, constants
├── config/          # App configuration & theming
├── core/            # Shared models, helper functions, core logic
├── features/
│   ├── auth/        # Login, registration & session flow
│   ├── home/        # Dashboard & discovery feed
│   ├── notes/       # Engineering notes browser
│   ├── books/       # Reference books catalog
│   ├── papers/      # Previous-year question papers
│   ├── jobs/        # Engineering job listings & filters
│   ├── file/        # PDF rendering & document viewer
│   ├── upload/      # Resource upload workflow
│   ├── download/    # Offline download manager
│   ├── profile/     # User profile, account & settings
│   └── components/  # Reusable UI widgets
├── model/           # Freezed + JSON-serializable data models
├── navigation/      # GoRouter route definitions & Dio/Retrofit setup
└── utility/         # BLoC observer & shared utilities
```

---

## Tech Stack

- **Framework & Language:** Flutter, Dart
- **State Management:** `flutter_bloc`, `equatable`, `freezed`
- **Networking & Serialization:** `dio`, `retrofit`, `json_serializable`, `pretty_dio_logger`
- **Navigation & Storage:** `go_router`, `hive`, `hive_flutter`, `shared_preferences`
- **UI & Media:** `lottie`, `flutter_svg`, `google_fonts`, `flutter_staggered_grid_view`, `pdf_image_renderer`, `file_picker`
- **Backend / Services:** `firebase_core`, `intl` localization

---

## Getting Started

```bash
git clone https://github.com/Harmanjaggi/lazy_engineer.git
cd lazy_engineer

flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
flutter run
```
