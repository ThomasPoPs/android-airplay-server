# Installing this fork on Android TV / Google TV

This guide builds the receiver from source and installs it on an Android TV or Google TV device, so that an iPhone, iPad or Mac can send videos, music and its screen to it over AirPlay.

- [What this fork changes](#what-this-fork-changes)
- [Requirements](#requirements)
- [1. Prepare the build environment](#1-prepare-the-build-environment)
- [2. Get the source code](#2-get-the-source-code)
- [3. Create a signing key](#3-create-a-signing-key)
- [4. Build the APK](#4-build-the-apk)
- [5. Install it on the TV](#5-install-it-on-the-tv)
- [6. Use it](#6-use-it)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Updating from upstream](#updating-from-upstream)
- [License and credits](#license-and-credits)

## What this fork changes

This fork follows [jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server) and adds three changes on top of it:

1. **Videos sent from Safari's AirPlay button play on the TV.** Safari sends the website's own HLS playlist URL (`https://…/master.m3u8?token=…`). Upstream routed such URLs to the relay used by the YouTube app, which could not handle relative playlist entries: the video never started (and debug builds aborted). The UxPlay patch [`0010`](app/src/main/cpp/patches/UxPlay/0010-direct-http-hls-and-master-guards.patch) hands `http(s)` URLs straight to the player, as an Apple TV does. It is the native part of [upstream pull request 86](https://github.com/jqssun/android-airplay-server/pull/86) by dypaul.
2. **Automatic receiver name.** By default the receiver is advertised as `<device name> AirPlay`, using the name set in the TV's settings, so the same APK gets a meaningful name on every device.
3. **Pinned build checksums.** The OpenSSL source tarball and the Gradle distribution downloaded during the build are verified against their official SHA-256 checksums.

## Requirements

| | |
|---|---|
| **Receiver** | Android TV or Google TV device, Android 7.0 or later |
| **Sender** | iPhone, iPad or Mac on the same network (same subnet) as the TV |
| **Build machine** | Linux x86_64, or Windows 10/11 with WSL 2 (Ubuntu). The native dependencies (OpenSSL, FFmpeg) are built with `configure`/`make`, which do not run on plain Windows. |
| **Disk space** | About 15 GB (Android SDK, NDK and build files) |

## 1. Prepare the build environment

**On Windows only:** install Ubuntu in WSL from a PowerShell window opened as administrator, then restart the computer and run every following command in the Ubuntu terminal:

```powershell
wsl --install -d Ubuntu-24.04
```

**System packages** (Ubuntu):

```bash
sudo apt update
sudo apt install -y git curl build-essential unzip zip openjdk-21-jdk-headless
```

**Android SDK command-line tools:**

```bash
mkdir -p ~/Android/Sdk/cmdline-tools
cd /tmp
curl -LO https://dl.google.com/android/repository/commandlinetools-linux_latest.zip
unzip -q commandlinetools-linux_latest.zip
mv cmdline-tools ~/Android/Sdk/cmdline-tools/latest
```

**SDK packages** (platform, build tools, NDK, CMake and `adb`):

```bash
~/Android/Sdk/cmdline-tools/latest/bin/android --no-metrics sdk install \
  platform-tools platforms/android-37.0 build-tools/37.0.0 ndk/27.0.12077973 cmake/3.22.1
```

Using the Android command-line tools means accepting the [Android SDK terms](https://developer.android.com/studio/terms). `--no-metrics` stops the tool from sending usage statistics to Google; add it to every `android` command. The NDK version must be exactly `27.0.12077973` (set in [`app/build.gradle.kts`](app/build.gradle.kts)).

Android Studio is optional: it is useful to read and edit the code, but every step here runs from the terminal.

## 2. Get the source code

```bash
mkdir -p ~/dev && cd ~/dev
git clone --recurse-submodules --shallow-submodules https://github.com/ThomasPoPs/android-airplay-server.git
cd android-airplay-server
git remote add upstream https://github.com/jqssun/android-airplay-server.git
```

The submodules (UxPlay, FFmpeg, libplist, openssl-cmake) are pinned to official upstream commits. The UxPlay patches in [`app/src/main/cpp/patches/UxPlay`](app/src/main/cpp/patches/UxPlay) are applied automatically at build time.

## 3. Create a signing key

Android only installs signed apps, and an update must be signed with the same key as the installed version. Create your own key once and keep it safe:

```bash
keytool -genkeypair -v -keystore ~/airplay-release.jks -alias airplay \
  -keyalg RSA -keysize 4096 -validity 10000
```

Then create `local.properties` at the root of the project (this file is ignored by Git, so your passwords stay on your machine):

```properties
sdk.dir=/home/<you>/Android/Sdk
storeFile=/home/<you>/airplay-release.jks
storePassword=<your keystore password>
keyAlias=airplay
keyPassword=<your key password>
```

> [!NOTE]
> For a quick personal build you can instead sign with the Android debug key (`~/.android/debug.keystore`, created by a first `./gradlew assembleDebug`; store and key password `android`, alias `androiddebugkey`). If you ever lose the key you signed with, you must uninstall the app before installing a new build, which resets its settings.

## 4. Build the APK

```bash
./gradlew assembleRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`. It contains the `armeabi-v7a`, `arm64-v8a` and `x86_64` native libraries, so it runs on most TVs. The first build takes a few minutes because OpenSSL and FFmpeg are compiled from source for each architecture; later builds take about two minutes.

## 5. Install it on the TV

### 5.1 Enable developer options

On the TV:

1. **Settings → System → About**, then select **Android TV OS build** seven times.
2. **Settings → System → Developer options**, then turn on **USB debugging**, and on Android 11 or later **Wireless debugging** too.
3. Note the TV's IP address (**Settings → Network & Internet**).

### 5.2 Connect `adb` over the network

```bash
ADB=~/Android/Sdk/platform-tools/adb
$ADB connect <TV-IP>:5555
```

The TV then asks to allow USB debugging: check **Always allow from this computer** and select **Allow**. You can check that the RSA key fingerprint shown on the TV matches your computer's key with:

```bash
awk '{print $1}' ~/.android/adbkey.pub | base64 -d | md5sum
```

If port 5555 is closed, use pairing instead: on the TV, open **Wireless debugging → Pair device with pairing code** and keep that window open, then:

```bash
$ADB pair <TV-IP>:<pairing-port> <6-digit-code>
$ADB connect <TV-IP>:<connection-port>
```

The pairing port is the one shown in the pairing window; the connection port is the one shown on the main **Wireless debugging** screen.

### 5.3 Install, grant the display permission, start once

```bash
$ADB install -r app/build/outputs/apk/release/app-release.apk
$ADB shell appops set io.github.jqssun.airplay SYSTEM_ALERT_WINDOW allow
$ADB shell am start -n io.github.jqssun.airplay/.MainActivity
```

- **Why the permission:** after a reboot the receiver runs in the background without its screen. When a sender connects, the app brings its screen to the front to show the picture, but Android 10 and later block that unless the app may *display over other apps*. Without it you get the sound but no picture. The app never draws over other apps; it only uses this exemption to come to the front. You can grant or revoke it on the TV under **Settings → Apps → Special app access → Display over other apps → AirPlay Server**.
- **Why start it once:** Android does not send the boot notification to an app that has never been opened. After this first start, the receiver starts by itself every time the TV boots (setting `boot_auto_start`, on by default).

## 6. Use it

1. Connect the iPhone to the same Wi-Fi network as the TV.
2. In Safari, start a video, tap the AirPlay icon in the video player and choose **`<device name> AirPlay`**.
3. The TV fetches and plays the video itself: the iPhone acts as a remote (pause, seek, stop) and can be locked.

Screen mirroring works from **Control Center → Screen Mirroring**; music apps work from their AirPlay menu.

**Receiver name.** The automatic name is `<device name> AirPlay`, where the device name comes from **Settings → System → About → Device name** on the TV (or manufacturer and model if it is not set). It is read when the receiver starts, so a rename takes effect after the next reboot. You can set your own name in the app's settings, or over `adb`:

```bash
$ADB shell am broadcast -n io.github.jqssun.airplay/.SettingsReceiver \
  -a io.github.jqssun.airplay.SET_SETTING --es key server_name --es value "Living room"
```

> [!IMPORTANT]
> Do not use exactly the TV's own device name. Google TV already advertises that name on the network for its remote-control service, and Android then never publishes an AirPlay service with the same name: the receiver would be missing from the AirPlay list. An empty value restores the automatic name.

**Port.** The receiver listens on port 7000. If another AirPlay receiver app on the same TV already uses it, choose another port:

```bash
$ADB shell am broadcast -n io.github.jqssun.airplay/.SettingsReceiver \
  -a io.github.jqssun.airplay.SET_SETTING --es key server_port --es value 7300
```

## Limitations

- **DRM-protected content** (Netflix, Disney+, the Apple TV app…) cannot play on a third-party receiver.
- **The TV downloads the video itself, without Safari's cookies.** A site that requires a logged-in session or checks where requests come from may refuse it.
- **Some web players only offer AirPlay when they provide an HLS stream.** Without an AirPlay icon, use screen mirroring.
- **HLS playlists whose URL has no `.m3u8` extension** may still fail ([upstream issue 111](https://github.com/jqssun/android-airplay-server/issues/111), not fixed here).

## Troubleshooting

| Symptom | What to check |
|---|---|
| The TV is not in the AirPlay list | Both devices are on the same network. `adb logcat -d \| grep NsdServiceManager` must show both `_airplay._tcp registered` and `_raop._tcp registered`. If only `_raop` appears, the name is the bare device name (see above). |
| Sound but no picture | The *display over other apps* permission is missing (step 5.3). |
| The receiver is not running after a reboot | The app was never opened since it was installed (step 5.3), or `boot_auto_start` is off. |
| A video does not start | Build a debug version with verbose native logs: in [`app/src/main/cpp/native_bridge.cpp`](app/src/main/cpp/native_bridge.cpp), change `LOGGER_ERR` to `LOGGER_DEBUG` in `raop_set_log_level`, run `./gradlew assembleDebug`, install `app/build/outputs/apk/debug/app-debug.apk`, then read `adb logcat \| grep AirPlayNative`. The `/play` request shows the URL sent by the iPhone. Revert the change afterwards. |

## Updating from upstream

```bash
git fetch upstream
git log --oneline main..upstream/main   # review what changed upstream before taking it
git -C app/src/main/cpp/third_party/UxPlay checkout -- .   # drop the patches applied by the last build
git rebase upstream/main                # replay this fork's commits on top
git submodule update --init --recursive
./gradlew assembleRelease
$ADB install -r app/build/outputs/apk/release/app-release.apk
git push --force-with-lease origin main
```

`git log --oneline upstream/main..main` always lists this fork's own commits. If the rebase stops on a patch under `app/src/main/cpp/patches/UxPlay`, upstream may have merged an equivalent fix: compare before keeping either version.

The UxPlay submodule always shows as modified after a build, because the patches are applied to its working tree. Do not commit it.

## License and credits

GNU General Public License v3.0, like upstream (see [LICENSE](LICENSE)).

- [jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server), the Android receiver this fork is based on
- [UxPlay](https://github.com/FDH2/UxPlay) for the AirPlay/RAOP server implementation
- dypaul, author of the Safari playback fix in upstream pull request 86
- [FFmpeg](https://ffmpeg.org) and [Next Player](https://github.com/anilbeesetti/nextplayer), as credited upstream

This project is not affiliated with Apple Inc. or Google LLC.
