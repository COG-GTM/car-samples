Android for Cars App Library Samples
===========================================
This directory contains sample apps that use Android for Cars App Library.
Please find the library documentation at https://developer.android.com/training/cars/navigation.

Prerequisites
--------------
- JDK 17. The modules compile with a Java 17 toolchain, so JDK 17 must be installed even if you
  run Gradle on a newer JDK (the Gradle 8.6 wrapper runs on JDK 17 to 21). Android Gradle Plugin
  8.4.2 fails on older JDKs with `Android Gradle plugin requires Java 17 to run`.
- The Android SDK with [Android 14 SDK Platform (API level 34)](https://developer.android.com/studio/releases/platforms)
  and Build-Tools 34. If the SDK licenses are accepted (`sdkmanager --licenses`), Gradle installs
  the platform and build tools on the first build.
- Android SDK Platform-Tools (`sdkmanager "platform-tools"`) for `adb`, to install the APKs.
- The apps run on Android 6.0 (API level 23) or newer for the `mobile` (projected) apps and
  Android 10 (API level 29) or newer for the `automotive` (embedded) apps.

Build and Run From Android Studio
-----------------------
In order to build app APKs,

1. Open the project in Android Studio: File -> Open -> Select this directory and click OK.

2. Select a sample app directory (e.g. `showcase`) in the `Project Structure` UI on the top left. Each sample app has two build targets, `showcase/mobile` is for the `projected` platform and `showcase/automotive` is for the `embedded` platform.

3. Select the module (e.g. `showcase/mobile`) and go to `Build -> Make Module`. The APKs
 will be generated in `<sample_app>/<platform>/build/outputs/apk`.

In order to install and run the apps,

1. Open this directory (`car_app_library`) in Android Studio.

2. Go to `Run -> Edit Configurations`, select the run configuration for a sample app module (e.g.
`showcase/mobile`). If you are building for the `mobile` platform, also select `Launch: Nothing
` in `General -> Launch Options`. Click `OK` to close the dialog.

3. Select `Run -> Run <sample_app>`, to run the app, which will just install it in the selected
 device.

Run From the Command Line
---------------------
The Gradle wrapper is committed, so Android Studio is not needed for command-line builds. Run the
commands below from this directory (`car_app_library`).

1. Point the build at your Android SDK. Create a `local.properties` file in this directory with
the following line (or set the `ANDROID_HOME` environment variable instead):

```
sdk.dir=<your android sdk directory path>
```

Without it, the build fails with:

```
SDK location not found. Define a valid SDK location with an ANDROID_HOME environment variable or
by setting the sdk.dir path in your project's local properties file at
'<project_path>/local.properties'.
```

2. Run `./gradlew :<sample_app>:<platform>:assemble` to assemble the APKs, where `<sample_app>` is
`showcase` or `navigation` and `<platform>` is `mobile` or `automotive`. E.g.

```bash
./gradlew :showcase:mobile:assemble
./gradlew :showcase:automotive:assemble
```

The debug APK is generated under the sample app's build directory, e.g.
`showcase/automotive/build/outputs/apk/debug/automotive-debug.apk`. The release APK is unsigned.

3. Install the debug APK you built with ADB:

```bash
adb install <sample_app>/<platform>/build/outputs/apk/debug/<platform>-debug.apk
```

E.g. for the Showcase automotive app:

```bash
adb install showcase/automotive/build/outputs/apk/debug/automotive-debug.apk
```

Run the Mobile Apps in the Desktop Head Unit (DHU)
-------------------------------------------
Follow the instructions in [Test Android apps for cars][1] to run the sample apps in the DHU.

In short, do the following:

1. [Enable the Android Developer Settings][2]
2. [Enable Unknown Sources in Android Auto][3]
3. [Run the DHU][4]

**Note**: In Android Q, there is no Android Auto app in the launcher. The way to get to the settings in that case is through Settings -> Apps & Notifications -> See all apps -> Android Auto -> Advanced -> Additional settings in the app.

Run the Automotive Apps in the Automotive OS Emulator
-------------------------------------------
To use the Automotive OS emulator, do the following:

1. Follow instructions to [run an Automotive OS emulator][5].
2. Follow instructions to [update the Template Host app][6].

[1]: https://developer.android.com/training/cars/testing
[2]: https://developer.android.com/studio/debug/dev-options
[3]: https://developer.android.com/training/cars/testing#step1
[4]: https://developer.android.com/training/cars/testing#running-dhu
[5]: https://developer.android.com/training/cars/testing#system-images
[6]: https://developer.android.com/training/cars/apps/automotive-os
