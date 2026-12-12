# MikeVideo for Android

MikeVideo backs up camera videos to MikeVideo Cloud and plays the cloud library using
Media3 HLS. Background sync defaults to unmetered Wi-Fi and checks battery level.
Interrupted uploads can resume. Clips appear in the cloud library as they upload,
encode and become ready to play.

The app uses Kotlin and Jetpack Compose. Its package is `com.mikeos.video` and it
requires Android 12 (API 31) or newer. It compiles against and targets API 35.

## Build and install

Use JDK 17 and Android SDK Platform 35. Build with the Gradle wrapper.

```sh
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

For a trusted device build that uses MikeDaemon, supply the provisioned loopback
credential through the `MIKEVIDEO_DAEMON_TOKEN` environment variable via your
secret manager. MikeDaemon runs on the phone at `https://127.0.0.1:7743`. A build
without the variable has no daemon credential. A build supplied with a credential
embeds it in the APK, so keep that APK within the trusted deployment boundary.

The Android cloud client uses `https://video-api.osmike.com`. Device provisioning
and cloud access are required to verify authenticated sync and playback.
