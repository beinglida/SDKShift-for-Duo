# SDKShift for Duo

**English** | [简体中文](README.zh-CN.md)

Change an app's SDK version tag on iPhone Duo to explore display compatibility — **no reboot needed**.

SDKShift edits the SDK version iOS stores for each app (in LaunchServices). The default target follows your device's iOS version (27.1 → 27.1.0, 27.2.1 → 27.2.1); you can also set any custom version per app. It does not recompile apps or upgrade iOS, and it does not guarantee native Duo layouts.

## What's new in 1.0.6

- **Respring-to-apply button after writing.** After a successful write, a "Respring SpringBoard (no restart) to apply" button appears right on the current page, no need to switch tabs to find it.
- **Remove pending changes one by one.** Each queued change can be removed individually before applying; counts update in sync.
- **Simplified Chinese completed.** Forty missing zh-Hans strings filled in.

## What's new in 1.0.5

- **Fixed the iOS 27.3.1 "hotd0g cannot reach this path" bug.** Foundation's `stringByStandardizingPath` removes the `/private` prefix on iOS, so 1.0.4's route check never saw `Containers/Media` paths as reachable and skipped hotd0g. Paths are now standardized first and the `/private` spelling restored afterwards (the same order ForceDuo 2.1 uses).
- Everything from 1.0.4: hotd0g-first grant layer with verified opens, persistent directory grants, local Documents carrier fallback, 608-byte Bundle layout + on-device layout discovery, newest-store selection, stale lock clear, and **About → Diagnostics & logs** export.

## Supported versions

- **iOS 15.0 – 27.3.1**
- Writing the SDK tag relies on a sandbox escape (`worse_query`, or `hotd0g` as a no-App-Group route). Signing only decides whether the app installs and launches.

## Key features

- **No reboot.** After a write, SDKShift asks `lsd` (the LaunchServices daemon) to reload, then resprings SpringBoard. You don't have to restart the whole phone.
- **Per-app SDK tags.** Set a different SDK version for each app, with a before/after review before writing.
- **Safe by default.** Dry-run check, backup, verified write, and original values kept for Restore.
- **Nine languages.** English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch, Tiếng Việt (switch in **Apps → App language**).
- **On-device only.** No network lookups; avatars are generated locally.

## Install (prebuilt IPA)

Download the **unsigned** IPA from [Releases](https://github.com/beinglida/SDKShift-for-Duo/releases), sign it yourself, then install:

1. Download `SDKShift-unsigned.ipa` from the latest release.
2. Re-sign it with your certificate (enterprise, or a personal/developer account via Sideloadly, etc.). **Enable the App Groups capability** and use any `group.*` identifier registered to your team. The app reads whichever App Group is in its signature at launch, so no source edit is needed.
3. Install the signed IPA (MDM or `itms-services://` for enterprise; your signing tool handles personal installs).
4. Trust the certificate on the iPhone: **Settings → General → VPN & Device Management**.
5. Open the app, pick an app, set its SDK, and apply. Then tap **About → Respring**. No full reboot is required.

If the app says no App Group is available, the signature is missing the App Groups capability — re-sign with it enabled. The provisioning profile must include App Groups too, not just the certificate.

## Build from source

Requires macOS + Xcode 27.2 (iOS 27 SDK). Deployment target: iOS 27.0.

**Run on a device from Xcode:** open `SDKShift.xcodeproj`, pick your Team under Signing & Capabilities, add an App Groups capability with your own `group.*`, connect and trust the iPhone, enable Developer Mode, then build and run.

**Make an unsigned IPA** (to re-sign and distribute later):

```sh
./build-unsigned-ipa.sh      # output: build/SDKShift-unsigned.ipa
```

The App Group is **not hardcoded**. At launch the app reads `com.apple.security.application-groups` from its own signature and uses the first `group.*` entry, so any signer can use their own group without editing or recompiling the source.

## How to use

1. **Apps** tab: scan the app list (all apps show by default).
2. On an app card tap **Customize SDK**, enter a version such as `27.3.1`, and tap **Queue change**. Tap **Pending** in the bottom panel to review all old → new pairs.
3. Tap **1. Check without writing** and read the report (write-access and lock results).
4. Tap **2. Apply changes** and confirm. The app reloads `lsd`; then tap **About → Respring**. The change is live without a reboot.
5. Check the app on both screens and in both orientations.
6. To undo, tap **Restore** on an eligible app card, then apply and respring again.

Scanning clears the pending queue so stale selections can't be applied. App updates or a database rebuild can remove overrides. SDKShift uses its own data container and does not import another tool's original values.

## No-reboot refresh (how it works)

Full device restart is still the most reliable, but SDKShift offers a no-reboot path ported from [ForceDuoApp](https://github.com/34306/ForceDuoApp):

1. **Reload `lsd`** — after a verified write, the engine calls `reloadLaunchServices`: it locks the store (`UF_IMMUTABLE`), posts `AppleLanguagePreferencesChangedNotification`, and waits for the `com.apple.LaunchServices.database` notification (up to 8 s). If `lsd` doesn't reload, the change stays on disk and you're told to restart.
2. **Respring** — the **About → Respring** button shows a WebKit "NeoSpring" page (a stack of blurred 3D layers the render server cannot composite), which restarts SpringBoard. SpringBoard restarts; the device doesn't reboot.

If the reload didn't succeed, a full device restart is still supported and recommended.

## Tested apps

From an earlier test session (iPhone Duo / iOS 27.2, override target **27.2.0**), kept for reference:

| App | Bundle ID | Observed state |
| --- | --- | --- |
| Amazon | `com.amazon.Amazon` | SDK 27.2 · Forced |
| Apple Store | `com.apple.store.Jolly` | SDK 27.2 · Forced |
| Canvas | `com.instructure.icanvas` | SDK 27.2 · Forced |
| Chrome | `com.google.chrome.ios` | SDK 27.2 · Forced |
| eBay | `com.ebay.iphone` | SDK 27.2 · Forced |
| Honor of Kings (global) | `com.levelinfinite.sgameGlobal` | SDK 27.2 · Forced |
| Mystro | `MystroDriver.MystroDriverMobile` | SDK 27.2 · Forced |
| Poe | `com.quora.app.Experts` | SDK 27.2 · Forced |
| Uber Driver | `com.ubercab.UberPartner` | SDK 27.2 · Forced |
| X | `com.atebits.Tweetie2` | SDK 27.2 · Forced |
| Quark (夸克) | `com.quark.browser` | SDK 27.2 · Forced |
| Douyin (抖音) | `com.ss.iphone.ugc.Aweme` | SDK 27.2 · Forced |
| Honor of Kings (China / 王者荣耀) | `com.tencent.smoba` | SDK 27.2 · Forced |

After an app or iOS update, recheck and re-apply if needed.

## Troubleshooting

- **"Cache found but could not open its store"** — the cache exists but the sandbox request was refused. Open **About → Diagnostics & logs** and export the log; it shows which grant route was refused and why. On iOS 27.3.1 this was a grant-layer bug fixed in 1.0.4.
- **"Inode scan timed out"** — scanning didn't reach the cache in time; retry.
- **"Could not locate the LaunchServices cache"** — no matching cache found; the iOS version may be unsupported.
- **No App Group** — re-sign with the App Groups capability enabled (the provisioning profile must include it too).
- **About → hotd0g diagnostics** probes the same grant path Scan uses and reports which important directories it can reach (and how many entries they list).

The signing method does not change these errors: they happen after launch, so if every signer sees the same error on the same iOS build, it's the OS/exploit support, not the signature.

## Recover from another tool's override

If another tool changed an app's SDK tag, SDKShift can't infer the real original from the current value. Verify the app's Bundle ID and SDK version in a **backup made before that change**, then tap **Recover from backup** on its card:

1. Confirm the Bundle ID and current SDK.
2. Enter the version you verified in the backup and acknowledge it.
3. Review the queued recovery and run **Check without writing**, then apply and respring.
4. The old restore marker is cleared only after a successful write.

This does not import the whole database or prove the app's real build SDK. Never guess a target version.

## Validation and limits

- Earlier builds read 604-byte Bundle records and parsed 400 apps on iPhone Duo / iOS 27.2.
- Regression checks run on macOS without a device:

```sh
swiftc -parse-as-library Sources/ShiftWorkspace.swift Tests/WorkspaceChecks.swift -o /tmp/sdkshift-workspace-checks
/tmp/sdkshift-workspace-checks
python3 Tests/check_localizations.py
```

- The default target is derived locally from `ProcessInfo.operatingSystemVersion` (including the patch part). It is not queried online and not taken from Xcode's build SDK.
- No SDK writes happen at launch. Keep recovery data before uninstalling.

## Project layout

| File | Purpose |
| --- | --- |
| `Sources/ShiftInterface.swift` | SwiftUI interface (apps, history, about) |
| `Sources/ShiftWorkspace.swift` | Change requests, recovery points, persistence |
| `Sources/CacheGateway.swift` | Engine adapter and runtime localization |
| `Sources/FDEngine.m/.h` | Database access, parsing, verified writes, `lsd` reload |
| `Sources/worse_query.m/.h` | Sandbox-escape route (fallback, older builds) |
| `Sources/hotd0g.m/.h` | `hotd0g` sandbox-escape route (GPL-3.0, notices preserved) |
| `Sources/NeoSpring.m` + `Sources/respring.html` | WebKit "NeoSpring" respring (GPL-3.0, notices preserved) |
| `Sources/*.lproj` | Nine interface languages |

## Attribution and licensing

- [ForceDuoApp](https://github.com/34306/ForceDuoApp): cache engine, the `lsd` reload and WebKit "NeoSpring" respring (GPL-3.0). The WebKit technique is by neonmodder123, skadz108, rooootdev via GestaltX/Ketamine.
- [worse_query](https://github.com/forcequitOS/worse_query): GPL-3.0-or-later, notices preserved.
- [hotd0g](https://github.com/lostfnm/hotd0g): GPL-3.0, notices preserved.
- [Community SDK experiment](https://www.reddit.com/r/sideloaded/comments/1xvhqh4/release_experimental_duo_sdk_remove_the_black/): inspiration.

This is a derivative prototype, distributed as an unsigned IPA for personal re-signing. If you redistribute it, follow the GPL-3.0 terms above.

