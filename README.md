# Airchive

Airchive is a personal Android app for one LG air conditioner. It pairs live
ThinQ controls with energy history so you can check the AC, adjust a setting,
and see how much energy it used over a day, week, or month.

- **Live controls** include power, target temperature, mode, and fan settings
  supported by the configured AC.
- **Energy history** combines five-minute observations with finalized daily
  totals. Previously synced history stays available offline in a local Room
  database.

Live state and recorded history refresh independently. A recent energy reading
doesn't tell you whether the AC is reachable right now.

## Screenshots

| Home | Energy | History |
| :---: | :---: | :---: |
| <img src="docs/verification/shared-instrument/captures/matrix-synthetic-shell-detailed-Home-light-scale-1.0.png" width="240" alt="Home with temperature controls and today’s energy use"> | <img src="docs/verification/shared-instrument/captures/matrix-synthetic-shell-detailed-Energy-dark-scale-1.0.png" width="240" alt="Daily energy use and gaps in five-minute readings in dark mode"> | <img src="docs/verification/shared-instrument/captures/matrix-synthetic-shell-detailed-History-light-scale-1.0.png" width="240" alt="Cached readings and sync status"> |

These Android screenshots use sample data. Select an image to view it at full size.

## Build the Android app

Use JDK 25 to match CI. Install Android SDK Platform 36 and Build Tools 36.0.0,
then set `ANDROID_HOME` or point `sdk.dir` in `local.properties` to your SDK.
From the repository root, run the Gradle wrapper:

```sh
./gradlew :androidApp:assembleDebug
```

The APK is at `androidApp/build/outputs/apk/debug/androidApp-debug.apk`.
It runs on Android 8.0 (API 26) or newer. The debug build uses the checked-in
[mobile configuration](config/airchive-mobile.properties) and requires no
owner credentials to compile.

### Run on an emulator

Install Android Emulator and Platform Tools, then create an Android Virtual
Device (AVD). The helper defaults to `Medium_Phone_API_37.0`. Set
`AIRCHIVE_TEST_AVD` to use another installed AVD.

```sh
scripts/test-emulator.sh start
```

After the helper reports that the GPU-backed emulator is ready, run the
`export ANDROID_SERIAL=…` command it prints in the same terminal. This targets
the emulator even when a phone is connected. Then install the app and open
Airchive from the launcher.

```sh
./gradlew :androidApp:installDebug
```

## Connect the configured AC

The app expects an existing Airchive backend and an enrolled owner. It
doesn't substitute demo readings when access is missing.

1. **Sign in with Google** using the enrolled owner's account. The app reads
   recorded history from Firestore and caches it locally. The mobile client
   has read-only access to that history.
2. **Connect ThinQ in Settings** for live state and commands. Enter the
   country and LG ThinQ personal access token (PAT). The app verifies the
   configured AC and its supported controls before saving the token in
   Android Keystore-backed storage. Keep the token out of project files.

Signing out or switching accounts clears the previous owner's local history
and ThinQ token. Clearing only the history cache keeps the token.

## Verify changes

Run the shared host tests without an emulator:

```sh
./gradlew :shared:testAndroidHostTest
```

For the full pull request build, run:

```sh
./gradlew --continue \
  :shared:testAndroidHostTest \
  :androidApp:assembleDebug \
  :androidApp:assembleDebugAndroidTest \
  :androidApp:lintDebug
```

With the emulator serial exported as above, run device tests with
`./gradlew :androidApp:connectedDebugAndroidTest`. See the [CI guide](docs/ci.md)
for dependency checks and test reports.

## Where to look in the code

| Area | Starting point |
| --- | --- |
| Shared Compose UI, energy calculations, storage, and sync | [Kotlin Multiplatform sources](shared/src/commonMain/kotlin/cloud/airchive/shared) |
| Android entry point and platform integrations | [Android app](androidApp/src/main/kotlin/cloud/airchive/personal) |
| Google sign-in, Firestore reads, and offline history | [History integration](docs/live-history.md) |
| Credential verification and device commands | [ThinQ control flow](docs/thinq-control.md) |
| Signing and distribution | [Android releases](docs/android-release.md) and [app updates](docs/app-updates.md) |
| iOS scaffold and remaining platform work | [iOS setup](iosApp/README.md) |

Android is the working client. The iOS scaffold embeds the shared UI and
currently opens a setup-required screen.
