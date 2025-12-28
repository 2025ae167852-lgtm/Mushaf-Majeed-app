# Mushaf Majeed

A native Android + Wear OS Quran app built with Kotlin, Jetpack Compose, and Clean Architecture.

## Modules
- **app-phone**: Main Android app
- **app-wear**: Wear OS app
- **core-data**: Data sources (Room, DataStore, DataLayer)
- **core-domain**: Business logic, use cases, models
- **core-ui**: Shared Compose UI components

## Build
1. Open the project in Android Studio or VS Code.
2. Run `./gradlew assembleDebug` to build all modules.

## Requirements
- Android Studio Hedgehog or later
- JDK 17+
- Android SDK 34+

## License
MIT