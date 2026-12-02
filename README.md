<p align="center">
  <img src="https://raw.githubusercontent.com/Riteshp2001/mpvRx/master/fastlane/metadata/android/en-US/images/icon.png" width="96" height="96" alt="mpvRx app icon">
</p>
<h1 align="center">mpvRx Beta Updates</h1>
<p align="center"><strong>Signed Android builds from the latest mpvRx code.</strong></p>
<p align="center">
  <a href="https://github.com/Riteshp2001/mpvRx-updates/releases/latest"><strong>Download latest Beta</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Riteshp2001/mpvRx/releases/latest">Get Stable</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Riteshp2001/mpvRx">View source</a>
</p>
<p align="center">
  <a href="https://github.com/Riteshp2001/mpvRx/actions/workflows/build.yml"><img src="https://github.com/Riteshp2001/mpvRx/actions/workflows/build.yml/badge.svg?branch=master" alt="mpvRx CI build status"></a>
</p>

> **Beta is for testing.** Get fixes sooner, but expect occasional regressions.
> If you want the most reliable build, stay on [Stable](https://github.com/Riteshp2001/mpvRx/releases/latest).

## Get Beta updates in the app

1. On a sideload edition of mpvRx, open **Settings → About → Updates** and enable **Beta Update**.
2. Allow notifications if you want to be alerted when a new build is available.
3. Tap **Download** in the **Beta Update available** notification. mpvRx downloads and verifies the APK, then starts installation. Android may ask you to allow installs or confirm the update.

If you don't see **Beta Update** in an older version of mpvRx, install the matching [Beta APK](https://github.com/Riteshp2001/mpvRx-updates/releases/latest) once. You can also use **Check for Updates Now** in About instead of relying on notifications.

Checks run when you open the app and about every five minutes while the browser is open. Android decides when background checks can run. This feed is for **sideload builds only**; Google Play manages its own updates.

## Choose your APK

Keep the same variant as your current install unless you mean to switch. The in-app updater picks it for you.

| Variant | Choose it when… | File name starts with |
| --- | --- | --- |
| **Standard · arm64-v8a** | You use a recent Android phone, tablet, or TV. | `mpvRx-arm64-v8a-` |
| **Standard · Universal** | You are unsure which CPU architecture to use. | `mpvRx-universal-` |
| **Standard · Other ABIs** | You need 32-bit ARM or a specific x86 build. | `mpvRx-armeabi-v7a-`, `mpvRx-x86-`, `mpvRx-x86_64-` |
| **FongMi · Universal** | You use the FongMi native playback backend. | `mpvRx-fongmi-` |
| **No Vulkan · Universal** | Your device needs the OpenGL-only build. | `mpvRx-no-vulkan-` |

APKs support Android 8.0 and up. Every release links to its exact source commit and CI run and includes a `checksums.txt` file for SHA-256 verification.

## Switching versions

- **A Beta can show the same or a lower version number.** Android compares the internal version code, not the version printed on screen.
- **A rollback is rebuilt, not downgraded.** A compatible older source commit can be rebuilt with a higher Android version code and the same release signing key. Rollback releases are labeled and require your approval. The original, lower-code APK cannot replace a newer install.
- **To return to Stable**, turn off **Beta Update**. The next stable release with a higher Android version code can replace your Beta without uninstalling. Back up your settings before changing versions.

<details>
<summary><strong>How publishing works · Maintainers</strong></summary>

1. A successful `master` CI run in [mpvRx](https://github.com/Riteshp2001/mpvRx) builds and release-signs the seven sideload APKs. Pull requests are not published to this feed.
2. CI verifies the APKs and sends a delivery record to this repository. The [publish workflow](.github/workflows/publish.yml) checks all seven SHA-256 hashes before making the build available. This repository does not hold the Android signing key.
3. To publish a rollback, run **CI/CD Build** on `master` with `rollback_sha` set to an earlier full commit SHA. The commit must support CI versioning and use the same database schema. If a transfer fails after staging, dispatch **Publish mpvRx CI build** here to retry while the transfer is available.

</details>
