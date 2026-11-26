# Apk: Native Android App with Auth & Music Player

A native **Android (Java)** app that combines a secure account system with an offline music player. It talks to the [MyBackendApp](https://github.com/novasec-spec/MyBackendApp) REST API for authentication and showcases several Android platform features: a home-screen widget, a Quick Settings tile, app shortcuts, deep links and media notifications.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?logo=android&logoColor=white)
![Target SDK](https://img.shields.io/badge/targetSdk-35-blue)

## Features

### Accounts
- Register, log in and log out (including log out from all devices)
- Forgot password and reset password via email link (deep link back into the app)
- Email verification
- View and update your profile
- Session handling with access and refresh tokens (`SessionManager`)

### Music
- Scans the device for audio files (`READ_MEDIA_AUDIO`)
- Browse and play tracks
- Background playback in a foreground service with a media notification

### Android extras
- Home-screen **widget**
- **Quick Settings tile**
- Launcher **app shortcuts**
- Splash screen and Material Components UI
- Crash reporting with Sentry

## Tech stack

Java, Android SDK 35 (min SDK 23), AndroidX AppCompat, RecyclerView, Material Components, Gradle.

## Getting started

### Prerequisites

- JDK 17
- Android SDK (Android Studio, or the command-line tools, including on Termux)

### Build

```bash
git clone https://github.com/novasec-spec/Apk.git
cd Apk
gradle assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.

### Point it at your backend

The API base URL is set in `app/src/main/java/com/example/myapp/utils/Constants.java`:

```java
public static final String BASE_URL = "https://your-backend.example.com";
```

Run your own copy of [MyBackendApp](https://github.com/novasec-spec/MyBackendApp) and put its URL here.

## Project structure

```
app/src/main/java/com/example/myapp/
├── activities/   # Login, Register, Forgot/Reset password, Profile, Deep links
├── api/          # Background tasks for each API call + ApiClient
├── auth/         # SessionManager (token storage)
├── fragments/    # Home, Music, Search, Profile tabs
├── music/        # MusicScanner
├── service/      # MusicPlayerService (foreground playback)
├── model/        # User, Music, API response models
├── MyWidgetProvider.java     # Home-screen widget
├── MyCustomTileService.java  # Quick Settings tile
└── NotificationHelper.java
```

## Author

Built by [John Munga (novasec-spec)](https://github.com/novasec-spec).
