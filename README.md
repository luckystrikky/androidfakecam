<p align="center">
  <img src="assets/icon.png" width="168" alt="AndroidVirtualCam Geometric Viewfinder icon">
</p>

<h1 align="center">AndroidVirtualCam</h1>

<p align="center">
  <strong>Put your own photo, video, or live stream on the camera.</strong><br>
  A root-free virtual camera for modern Android. Try it free, then unlock Pro when the test looks right.
</p>

<p align="center">
  <a href="https://github.com/luckystrikky/androidfakecam/releases/download/v1.0.0/AndroidVirtualCam-v1.0.0.apk">
    <img src="https://img.shields.io/badge/Download-v1.0.0%20APK-FF6A1A?style=for-the-badge&logo=android&logoColor=white" alt="Download AndroidVirtualCam v1.0.0 APK">
  </a>
  &nbsp;
  <a href="https://virtualcam-pro.apps.grok.bot">
    <img src="https://img.shields.io/badge/Upgrade-Pro%20from%20%247.99-2EE59D?style=for-the-badge" alt="Upgrade to AndroidVirtualCam Pro">
  </a>
</p>

<p align="center">
  <a href="https://github.com/luckystrikky/androidfakecam/releases/download/v1.0.0/AndroidVirtualCam-v1.0.0.apk"><strong>Download AndroidVirtualCam-v1.0.0.apk</strong></a>
  ·
  <a href="https://github.com/luckystrikky/androidfakecam/releases/tag/v1.0.0">Release notes</a>
  ·
  <a href="#try-free-then-go-pro">Free vs Pro</a>
  ·
  <a href="#setup">Setup</a>
  ·
  <a href="https://virtualcam-pro.apps.grok.bot">Buy Pro</a>
</p>

<p align="center">
  <sub>SHA-256 <code>efa793bc813b3c78810bf27c120bc5a8dcd048f0a3ae6d332d599a90fdfd23de</code> · 13,583,959 bytes · version 1.0.0</sub>
</p>

---

## What it does

AndroidVirtualCam feeds your media into a camera app you choose. Open **Feed**, pick the picture or clip. Open **Targets**, patch that camera app. Open **System** for Shizuku, your Pro license, and bug reports.

The control deck is matte obsidian with signal-amber accents. The companion installs like a normal APK. It bundles an LSPatch runtime and uses [Shizuku](https://shizuku.rikka.app/download/) so the target app can be patched with wireless debugging.

**Start free.** Confirm one camera app works on your phone. **Then upgrade** if you want the watermark gone, longer sessions, more apps, and Full HD video.

## Try free, then go Pro

| | Free test | Pro |
| --- | --- | --- |
| Price | **$0** | **[$7.99 / month](https://virtualcam-pro.apps.grok.bot)** or **[$49.99 lifetime](https://virtualcam-pro.apps.grok.bot)** |
| Best for | Checking one camera app | Daily use |
| Target apps | 1 test app | Unlimited |
| Media | Still photo only | Still photo, Full HD video, live streams |
| Watermark | Subtle corner watermark | Removed |
| Session length | 5-minute active session cap | Unlimited |
| Front / rear feeds | One test feed | Independent front and rear feeds |
| Quick-switch deck and Quick Settings tile | — | Included |
| Live transform controls | — | Zoom, pan, mirror/flip, brightness |
| Synced video audio | — | Included |
| Devices | This phone | Up to 2 personal devices |

<p align="center">
  <a href="https://github.com/luckystrikky/androidfakecam/releases/download/v1.0.0/AndroidVirtualCam-v1.0.0.apk">
    <img src="https://img.shields.io/badge/1.%20Download%20Free-APK-FF6A1A?style=for-the-badge" alt="Download the free APK">
  </a>
  &nbsp;
  <a href="https://virtualcam-pro.apps.grok.bot">
    <img src="https://img.shields.io/badge/2.%20Upgrade%20to%20Pro-Checkout-2EE59D?style=for-the-badge" alt="Upgrade to Pro">
  </a>
</p>

Pro is sold on the [AndroidVirtualCam Pro page](https://virtualcam-pro.apps.grok.bot). After checkout, activate the license in the System station.

**Pro also unlocks**

- Live RTSP / RTMP / HLS / MJPEG stream input, including OBS and similar sources
- Independent front and rear camera feeds
- Floating quick-switch media deck and Quick Settings tile
- Live transform controls for zoom, pan, mirror/flip, and brightness
- Synced video audio injection

## Setup

Root is not part of this path. Use Shizuku and wireless debugging.

1. **Allow the APK install.** Permit the browser or file manager you used to download AndroidVirtualCam to install unknown apps.
2. **Install Shizuku** from the [official download page](https://shizuku.rikka.app/download/), [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api), or [GitHub Releases](https://github.com/RikkaApps/Shizuku/releases).
3. **Start Shizuku with wireless debugging.** Turn on Developer options and Wireless debugging, pair Shizuku with the pairing code, then start Shizuku. The [Shizuku setup guide](https://shizuku.rikka.app/guide/setup.html) shows the pairing screens. After a reboot, start Shizuku again.
4. **Install AndroidVirtualCam** from the [v1.0.0 APK](https://github.com/luckystrikky/androidfakecam/releases/download/v1.0.0/AndroidVirtualCam-v1.0.0.apk), open it, and grant Shizuku when asked.
5. **Choose media on Feed.** Free uses a still photo. Pro can also load a video or a stream URL.
6. **Pick the target app on Targets.** Patching replaces the original app, so uninstall that original app first. Confirm the system install prompt, then open the patched app.
7. **Keep the patch in place.** A Play Store update of the target app overwrites the patched build. After an update, uninstall the store copy and patch again from Targets.

If Shizuku can install packages, AndroidVirtualCam uses that path. Otherwise Android shows the normal system install prompt.

**You need**

- Android 9 (API 28) or newer. Shizuku wireless debugging needs Android 11 or newer.
- A camera app you are willing to replace with a patched copy.
- Shizuku installed, paired, and running.
- Permission to install unknown apps for the installer you use.
- Network access for Pro license checks, live streams, and bug reports.

## FAQ

**Does this need root?**  
No. AndroidVirtualCam does not need root. Setup uses Shizuku and wireless debugging instead.

**Should I buy Pro before trying the app?**  
Start with Free. It is a watermarked test: 1 test app, still photo only, a subtle corner watermark, and a 5-minute active session cap. If that camera app works, upgrade to Pro.

**What does Pro change?**  
Pro removes the watermark and unlocks unlimited sessions, unlimited apps, and Full HD video injection, plus live streams, dual camera feeds, the quick-switch deck, transform controls, and synced audio.

**Why do I have to uninstall the original app?**  
The patched APK is a re-signed replacement. Android will not install it over the store copy while the original signature is still present. Uninstall first, then patch.

**The camera went back to normal after an update.**  
Play Store updates overwrite the patched app. Uninstall the updated store copy and patch it again from Targets.

**Shizuku stopped after I restarted the phone.**  
Wireless debugging sessions end on reboot. Open Shizuku and start it again, then return to AndroidVirtualCam.

**Which stream URLs work on Pro?**  
Paste an `rtsp://`, `rtmp://`, or `http(s)://` URL. The Feed station accepts RTSP, RTMP, HLS, and MJPEG.

**Can I send front and rear cameras different media?**  
Yes, on Pro. Free uses one test feed.

**How do I report a bug?**  
Open the System station and send a report from there. Include the device name, Android version, the camera app you patched, and what went wrong. Leave license keys and payment details out of the report.

**How do I check the download?**  
Compare the APK SHA-256 with `efa793bc813b3c78810bf27c120bc5a8dcd048f0a3ae6d332d599a90fdfd23de`.

## Limitations

- Compatibility depends on the camera app. Some apps refuse a re-signed APK, use a camera path the module does not cover, or crash after patching. Use the Free test on one app before you buy Pro.
- Patching replaces the original app. App data for that package is removed when you uninstall it.
- Play Store updates overwrite the patch.
- Free is a compatibility test: one app, still photos, a corner watermark, and a 5-minute session.
- Live streams, Full HD video, dual camera feeds, the floating deck, Quick Settings tile, transform controls, and synced audio are Pro features.
- AndroidVirtualCam does not ship camera presets or beauty filters.
- Shizuku must be running while you patch and install. After a reboot, start Shizuku again.
- Split or otherwise unusual app packages can fail to patch. The Targets station reports the install result.

## License and credits

AndroidVirtualCam is released under the [GNU General Public License v3.0](LICENSE).

This project builds on:

- [Cross2pro/android_VCAM-Revise](https://github.com/Cross2pro/android_VCAM-Revise), the revised Xposed virtual camera forked from [w2016561536/android_virtual_cam](https://github.com/w2016561536/android_virtual_cam)
- [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch), the root-free patcher runtime bundled with the app (upstream [LSPosed/LSPatch](https://github.com/LSPosed/LSPatch))
- [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku), installed separately for the root-free install path

See [NOTICE](NOTICE) for the short credit list.

The v1.0.0 APK on the Releases page is the signed companion build.
