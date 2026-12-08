------------------------
# Importan Information:
------------------------
  - In order to build GeckoView (and Firefox) for Android a Linux Machine is required (it doesn't build under Windows. "./mach bootstrap" and "./mach build" fails to work correctly).
  - Buidling Wolvic in Android Studio under Windows works fine.
  - Building GeckoView is required just once.
  - In "moz_external_vr.h" check "static const int32_t kVRExternalVersion = 20;". This is the protocol version used to exchange data with the engine for WebXR and needs to be the same in Wolvic and Gecko.


-------------------------------
# Avantis build (Chromium engine)
-------------------------------
This fork ships the **Chromium** variant of Wolvic. Avantis headsets (CVR6) use the **`aosp`** flavour.

### Clone

```bash
git clone --recurse-submodules git@github.com:LearnHub/wolvic.git
cd wolvic
git remote add upstream https://github.com/Igalia/wolvic.git   # Igalia's repo, for syncing
git remote set-url --push upstream no_push
```

The Igalia `third_party` repo is **not** needed for `aosp`. That flavour uses the Khronos OpenXR loader from Maven.
The Snapdragon Spaces loader the `spaces` flavour needs is committed at `third_party/spaces/libopenxr_loader.so`.

### Prebuilt Chromium engine

Unlike upstream, the engine is committed to this repo. It is **five files from one engine build**. Always update all
five together: a mismatch (for example a V8 snapshot from a different build) makes every renderer crash at startup.

| File | Contents |
|---|---|
| `CHROMIUM_PREBUILT_AARS/Content.aar` | Engine (`libcontent_native.so`) and its Java side |
| `CHROMIUM_PREBUILT_AARS/ChromiumUi.aar` | Chromium UI classes and resources |
| `app/src/chromium/assets/icudtl.dat` | ICU data |
| `app/src/chromium/assets/snapshot_blob_64.bin` | V8 startup snapshot |
| `app/src/chromium/assets/wolvic.pak` | Engine resources |

The build uses `CHROMIUM_PREBUILT_AARS/` automatically, so `local.properties` only needs `sdk.dir`. To build against
a different engine (for example one you built yourself), set `chromium_aar=/absolute/path/to/aars` in
`local.properties`. That overrides the default, but you still have to copy the three asset files into
`app/src/chromium/assets/` yourself.

To build the engine, follow [CHROMIUM.md](CHROMIUM.md). For an arm64 release build, `args.gn` also needs:

```
enable_jni_multiplexing = false
use_hashed_jni_names = false
include_both_v8_snapshots = false
use_v8_context_snapshot = false
```

The first two avoid a `kJniZeroHash` link error. The last two make the engine use `snapshot_blob.bin`
(copied as `snapshot_blob_64.bin`). Otherwise it expects a `v8_context_snapshot_64.bin` that is never packaged, and
every page process aborts with "Error loading V8 startup snapshot file".

GitHub refuses files over 100 MiB. `Content.aar` is about 83 MiB, so check its size before committing a new engine.

### Build

Use JDK 21; the Android Studio JBR works. Debug builds are signed with the debug key:

```bash
./gradlew assembleAospArm64ChromiumGenericDebug
```

Release builds (`assembleAospArm64ChromiumGenericRelease`) are signed with the Avantis key when these Gradle
properties are set outside the repo, e.g. in `~/.gradle/gradle.properties`: `avn.store.file`,
`avn.store.password`, `avn.key.alias` and `avn.key.password`.


-------------------
# Wolvic XR Browser
-------------------

The goal of the Wolvic project is to create a full-featured browser exclusively AR and VR headsets.

You can find us in [wolvic.com](https://www.wolvic.com), Mastodon [@WolvicXR](https://floss.social/@WolvicXR), Twitter [@wolvicxr](https://twitter.com/wolvicxr), and at [info@wolvic.com](mailto:info@wolvic.com).

Want to learn more about Wolvic? Read our [FAQ](https://wolvic.com/en/faq)!

## Setup instructions

> For setup instructions using the development version of the Chromium backend check [this instructions out instead](CHROMIUM.md)

### GeckoView local substitution

After [PR #70](https://github.com/Igalia/wolvic/pull/70), WebXR sessions won't work with the prebuilt maven GeckoView libraries because that PR introduced a change in the GeckoView protocol. So you have to build GeckoView manually by applying patches at [this repository](https://github.com/Igalia/wolvic-gecko-patches).

This could be done either by using a [local maven repository](http://mozac.org/contributing/testing-components-inside-app) (quite cumbersome), or via Gradle's [dependency substitutions](https://docs.gradle.org/current/userguide/dependency_resolution.html) (not at all cumbersome!).

Currently, the substitution flow is streamlined for some of the core dependencies via configuration flags in `local.properties`. You can build against a local checkout of the following dependencies by specifying their local paths:
- [GeckoView](https://hg.mozilla.org/releases/mozilla-release/tags), specifying its path via `dependencySubstitutions.geckoviewTopsrcdir=/path/to/mozilla-release` (and, optionally, `dependencySubstitutions.geckoviewTopobjdir=/path/to/topobjdir`). See [Bug 1533465](https://bugzilla.mozilla.org/show_bug.cgi?id=1533465).
  - This assumes that you have built, packaged, and published your local GeckoView -- but don't worry, the dependency substitution script has the latest instructions for doing that.
  - If you want to build for different architectures at the same time, you can specify the aarch64 path via `dependencySubstitutions.geckoviewTopobjdir` while the x86_64 path via `dependencySubstitutions.geckoviewTopobjdirX64`

Do not forget to run a Gradle sync in Android Studio after changing `local.properties`. If you specified any substitutions, they will be reflected in the modules list, and you'll be able to modify them from a single Android Studio window.

For step by step guide check [here](https://github.com/Igalia/wolvic/wiki/Developer-workflow#building-gecko).

### Clone Wolvic

```bash
git clone git@github.com:Igalia/wolvic.git
cd wolvic
```

### Clone the third-party repo

If you're developing for the Oculus, Huawei, Pico, or VIVE, you need to clone the repo with third-party SDK files.

```bash
wolvic$ git clone git@github.com:Igalia/wolvic-third-parties.git third_party
```

This repo is only available to Igalia members. If you have access to the relevant SDK but not this repo, you can manually place them here:

 - `third_party/OVRPlatformSDK/` for Oculus (should contain a `Android` and `Include` folders)
 - `third_party/hvr/` for Huawei (should contain  `arm64-v8a`, `armeabi-v7a` and `include` folders)
 - `third_party/picoxr` [Pico OpenXR Mobile SDK](https://developer-global.pico-interactive.com/sdk?deviceId=1&platformId=3&itemId=11) (should contain `libs` folders, among other things that are not necessary for Wolvic)
 - `third_party/spaces` [for Snapdragon Spaces](https://spaces.qualcomm.com/)(should contain `libopenxr_loader.aar`)
 - `third_party/aliceimu/` for [Huawei Vision Glass](https://consumer.huawei.com/cn/wearables/vision-glass/) (should contain an `.aar` file with the IMU library for the glasses)

The [repo in `third_party`](https://github.com/Igalia/wolvic-third-parties) can be updated like so:

```bash
pushd third_party && git fetch && git checkout main && git rebase origin/main && popd
```

### Fetch Git submodules

You may need to set up [two-factor authentication](https://blog.github.com/2013-09-03-two-factor-authentication/#how-does-it-work-for-command-line-git) for the command line.

```bash
wolvic/third_party$ git submodule update --init --recursive
```

You can build for different devices:

- **`oculusvr`**: Oculus Quest
- **`hvr`**: Huawei VR Glasses
- **`picoxr`**: Pico 4 and (untested) Pico Neo 3
- **`lynx`**: Lynx R1
- **`spaces`**: Lenovo A3
- **`visionglass`**: Huawei Vision Glass
- **`aosp`**: MagicLeap2 (but should work for any other AOSP device using OpenXR)
- **`pfdmxr`**: PFDM YVR1, PFDM YVR2 and PFDM MR

For testing on a non-VR device:

- **`noapi`**: Runs on standard Android phones without a headset

Building for Huawei requires access to its SDKs which is not included in this repo.

The command line version of `gradlew` requires JDK 11. If you see an error that Gradle doesn't understand your Java version, check which version of you're using by running `java -showversion` or `java -version`. You're probably using and older JDK, which won't work.

*Open the project with [Android Studio](https://developer.android.com/studio/index.html)* then build and run it. Depending on what you already have installed in Android Studio, the build may fail and then may prompt you to install dependencies. Just keep doing as it suggests. To select the device to build for, go to `Tool Windows > Build Variants` and select a build variant corresponding to your device.

## Local Development

> By default Wolvic will try to download prebuilt GeckoView libraries from [Mozilla's maven repositories](https://maven.mozilla.org/maven2/org/mozilla/geckoview/?prefix=maven2/org/mozilla/geckoview/), where WebXR won't work and that should be used just for testing the 2D browser or to download browser features. If you want to have this, just skip the *GeckoView local substitution* part of the [Setup instructions](#setup-instructions).

## Install dev and production builds on device simultaneously

You can enable a dev applicationID sufix to install both dev and production builds simultaneously. You just need to add this property to your `user.properties` file:

```ini
simultaneousDevProduction=true
```
## Locally generate Android release builds

Local release builds can be useful to measure performance or debug issues only happening in release builds. Insead of dealing with release keys you can make the testing easier just adding this property to your `user.properties` file:

```ini
useDebugSigningOnRelease=true
```

Note: the release APKs generated with a debug keystore can't be used for production.

## Generate builds with a static version code

By default, each build will be assigned an auto-generated version code, which is derived from the date when the build was created. This behavior interferes with Gradle's caching mechanism and unnecessarily re-runs tasks that depend on the version code, leading to longer build times. You can work around this by temporarily using a static version code that persists between builds. This can be done by setting this property in your `user.properties` file:

```ini
useStaticVersionCode=true
```

## Compress assets

ETC2 compression is used to improve performance and memory usage. Raw assets are placed in the `uncompressed_assets` folder. You can generate the compressed textures using the compressor utility in `tools/compressor`. You need to set up [etc2comp](https://github.com/google/etc2comp) and make it available on your PATH before running the script. Run this command to generate the compressed assets:

```bash
cd tools/compressor
npm install
npm run compress
```

## Locale support

For more info on localization, how it works in the Wolvic XR project, and how to correctly edit localizable text in the application, please see our [localization wiki page](https://github.com/Igalia/wolvic/wiki/Localization).

## Development troubleshooting

### `Device supports , but APK only supports armeabi-v7a[...]`

Enable [USB Remote Debugging](https://github.com/MozillaReality/FirefoxReality/wiki/Developer-Info#remote-debugging) on the device.

### **`Firefox > Web Developer > WebIDE > Performance`** gets stuck with greyed out "stop and show profile"

Restart Wolvic XR and close and re-open the WebIDE page.

### **`Tool Windows > Build Variants`** list is empty

1. If you're not on the latest version, update Android Studio from **`Android Studio > Check for Updates…`**.
2. Run **`File > Sync Project with Gradle Files`**.

## Debugging tips

- When using the native debugger you can ignore the first SIGSEGV: address access protected stop in GV thread. It's not a crash; you can click *Resume* to continue debugging.
- On some platforms such as Oculus Go the native debugger stops on each input event. You can set this LLDB post-attach command in Android Studio to fix the problem: `pro hand -p true -s false SIGILL`
- You can use `adb shell am start -a android.intent.action.VIEW -d "https://aframe.io" com.igalia.wolvic/com.igalia.wolvic.VRBrowserActivity` to load a URL from the command line
- You can use `adb shell am start -a android.intent.action.VIEW  -n com.igalia.wolvic/com.igalia.wolvic.VRBrowserActivity -e homepage "https://example.com"` to override the homepage
- You can use `adb shell setprop debug.oculus.enableVideoCapture 1` to record a video on the Oculus Go. Remember to run `adb shell setprop debug.oculus.enableVideoCapture 0` to stop recording the video.
    - You can also record videos on the Oculus Go by exiting to the system library, and from the Oculus tray menu (toggle with the Oculus button on the controller): **`Sharing > Record Video`**
- You can set `disableCrashRestart=true` in the gradle `user.properties` to disable app relaunch on crash.
