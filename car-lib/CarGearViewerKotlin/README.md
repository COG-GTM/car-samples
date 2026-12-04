AAOS Car Gear Viewer (Kotlin)
===========================================
Demonstrates connecting to the Car API and listening for gear change events. Works on
Android P (API 28) and above.

Introduction
============
This app allows a user to see the current gear on the main infotainment screen (IVI).

The app connects to the Car API and subscribes to gear change events using `CarPropertyManager`.
If it receives a change event, it updates the UI; if it receives an error events, it just logs them.

Please find Car API documentation on https://developer.android.com/reference/android/car/packages
and car services source code at
https://cs.android.com/android/platform/superproject/+/master:packages/services/Car/car-lib

Prerequisites
--------------

- JDK 11. The project uses Gradle 5.6.4, which fails to start on JDK 17 or newer.
- The Android SDK with [Android 10 SDK Platform (API level 29) Revision 5](https://developer.android.com/studio/releases/platforms#10)
  or newer (earlier revisions lack the `android.car` library the app uses).
  If the SDK licenses are accepted (`sdkmanager --licenses`), Gradle installs Build-Tools 29.0.3
  on the first build.
- Android SDK Platform-Tools (`sdkmanager "platform-tools"`) for `adb`, to install the APK.
- A device or emulator running Android Automotive OS P (API level 28) or newer.

Getting Started
---------------
This sample uses the Gradle build system. To build it from the command line, run the following
from this directory (`car-lib/CarGearViewerKotlin`):

1. Create a `local.properties` file in this directory with the line
`sdk.dir=<your android sdk directory path>` (or set the `ANDROID_HOME` environment variable).

2. Build with JDK 11, replacing `/path/to/jdk-11` with your JDK 11 home (e.g.
`/usr/lib/jvm/java-11-openjdk-amd64` on Ubuntu):

```bash
JAVA_HOME=/path/to/jdk-11 ./gradlew build
```

3. Install the debug APK on the Android Automotive OS device or emulator:

```bash
adb install automotive/build/outputs/apk/debug/automotive-debug.apk
```

4. Open the app on the device. On an emulator, you can change the gear with
`adb shell cmd car_service inject-vhal-event 289408001 <gear>`, where `<gear>` is `1` (neutral),
`2` (reverse), `4` (park) or `8` (drive).

You can also use "Import Project" in Android Studio.

Support
-------

- Stack Overflow: https://stackoverflow.com/questions/tagged/android-automotive
