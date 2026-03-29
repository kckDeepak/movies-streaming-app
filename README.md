# Movies Streaming App

A Flutter UI app that showcases a movie streaming experience with a home feed, categories, and a movie details page.

The project is currently focused on front-end presentation with local assets (no backend/API integration yet), making it a great base for learning Flutter UI composition or bootstrapping a movie app interface.

## Features

- Immersive full-screen experience using system UI immersive sticky mode
- Home screen with:
  - Greeting/profile header
  - Search input
  - Upcoming movies carousel
  - New movies horizontal list
- Category screen with a discover list
- Movie details screen with:
  - Cover/header artwork
  - Poster + play button focus area
  - Action buttons (add, favorite, download, share)
  - Description section
  - Recommended movies strip
- Custom bottom navigation bar
- Local image asset driven UI

## Tech Stack

- Flutter
- Dart
- Material Design widgets

## Project Structure

```text
lib/
	main.dart
	pages/
		HomePage.dart
		CategoryPage.dart
		MoviePage.dart
	widgets/
		CustomNavBar.dart
		MoviePageButtons.dart
		NewMoviesWidget.dart
		RecommendWidget.dart
		UpcomingWidget.dart
images/
	1.jpg ... 10.jpg
	up1.jpg ... up3.jpg
	cover.jpg
	profile.jpg
```

## How It Works

- App entry: `MyApp` in `lib/main.dart`
- Named routes:
  - `/` -> Home page
  - `categoryPage` -> Category page
  - `moviePage` -> Movie page
- Reusable UI sections are split into widgets under `lib/widgets`
- Movie and category content is currently static and generated from local image naming patterns (`images/1.jpg`, `images/up1.jpg`, etc.)

## Getting Started

### Prerequisites

- Flutter SDK installed
- A configured Flutter environment (`flutter doctor` should pass)
- An emulator/simulator or physical device

### Install and Run

```bash
flutter pub get
flutter run
```

### Build Release Artifacts

```bash
# Android APK
flutter build apk

# Android App Bundle
flutter build appbundle

# iOS (macOS required)
flutter build ios

# Web
flutter build web
```

## Assets

Image assets are declared in `pubspec.yaml` via:

```yaml
flutter:
	assets:
		- images/
```

If you add or rename assets, run:

```bash
flutter pub get
```

## Current Limitations

- No API/data layer yet (all data is static)
- Search field is presentational only
- Favorite/profile bottom-nav actions are placeholders
- No state management solution is wired for dynamic data
- No dedicated unit/widget test coverage for app pages yet

## Suggested Next Improvements

1. Add a movie model and repository layer
2. Connect to a real movie API (for example TMDB)
3. Introduce state management (Provider, Riverpod, Bloc, etc.)
4. Add navigation argument passing for movie-specific detail pages
5. Implement search/filter logic
6. Add responsive/adaptive behavior for tablets and web
7. Add widget and integration tests

## Development Notes

- Keep reusable UI in `lib/widgets`
- Keep route names centralized in one place as the app grows
- Prefer consistent naming (`snake_case.dart`) if doing a naming cleanup later

## Useful Commands

```bash
# Analyze code
flutter analyze

# Run tests
flutter test

# Format Dart files
dart format lib test
```

## Flutter Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
