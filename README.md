<p align="center">
  <img src="icon-1024.png" width="120" alt="hotd0g app icon">
</p>

<h1 align="center">hotd0g</h1>

<p align="center">One-tap sandbox escape checker for iPhone | SwiftUI and Liquid Glass | reaches <code>/private/var/mobile/Media</code> from inside the app sandbox and proves it in the log.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS%2017%2B-2EA44F" alt="Platform: iOS 17+">
  <a href="https://github.com/c12n/hotd0g-pwnd/releases/latest"><img src="https://img.shields.io/github/v/release/c12n/hotd0g-pwnd?label=Latest%20release&color=2EA44F" alt="Latest release"></a>
  <a href="https://github.com/c12n/hotd0g-pwnd/releases"><img src="https://img.shields.io/github/downloads/c12n/hotd0g-pwnd/total?label=Downloads&color=2EA44F" alt="Downloads"></a>
  <img src="https://img.shields.io/github/license/c12n/hotd0g-pwnd?color=2EA44F" alt="License: GPL-3.0">
</p>

<p align="center">
  📥 <a href="https://github.com/c12n/hotd0g-pwnd/releases/latest"><b>Download v2.0</b></a> | 🧭 <a href="#-how-it-works"><b>How it works</b></a> | ❓ <a href="#-faq"><b>FAQ</b></a> | 🐛 <a href="https://github.com/c12n/hotd0g-pwnd/issues"><b>Report an issue</b></a>
</p>

`v2.0` | Liquid Glass redesign | status card with device, iOS build, bundle ID and Siri entitlement state, check history, log copy and share, and a built-in signing guide. The proof itself is unchanged: the line `hello iPhone you're pwnd` prints only after every check passes.

> [!NOTE]
> **Built on hotd0g.** The sandbox escape and the Objective-C shim are the work of Simon Münch ([lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)), GPL-3.0. This repo is a checker app around that public proof of concept, with connection fixes for iOS 27 (direct `resolveBookmarkData` probe, fresh-connection retries, reply-class whitelisting) and a SwiftUI front end. Full credit in [CREDITS.md](CREDITS.md).

---

## 🌟 Features

| **One-tap proof**<br>Tap once. The app checks the sandbox baseline, connects to VoiceShortcuts XPC, runs the escape to the Media root, verifies readable, writable and listable, lists the directory, and only then logs `hello iPhone you're pwnd`. | **Nothing written, nothing read**<br>The checker never writes outside its sandbox, never reads file contents, and never touches other apps' containers. The listing is names and count only. |
| :--- | :--- |
| **Liquid Glass UI**<br>SwiftUI with Liquid Glass cards on iOS 26 and later, material fallback on earlier versions. Works on iOS 17 and up. | **Signing status at a glance**<br>Device model, iOS version and build, bundle ID, and whether the Siri entitlement survived signing, shown before you even tap. |
| **Full log, copy and share**<br>Every step is logged live, including the exact failure stage. Copy it or share it straight from the app. | **Check history**<br>Every run is recorded on device with its date, result, and iOS build, so you can see the day an update patches the bug. |
| **Built-in signing guide**<br>The 4097 checklist that took real debugging to learn, inside the app: entitlement, profile, and bundle ID match. | **Honest failure**<br>If any check fails, the log says which one and the proof line never prints. No fake success state. |

---

## 🧭 How It Works

The public hotd0g bug lives in `siriactionsd`: its VoiceShortcuts XPC service resolves FileProvider bookmark identifiers without the access check its sibling methods have. Chained with a PhotosFileProvider path traversal, a sandboxed app can obtain a sandbox extension token for `/private/var/mobile/Media`.

This app runs that chain once, then verifies from its own process: baseline denied before, token class read-write, path canonicalized and matched, `W_OK` granted, directory listed. All of it has to pass before the proof line prints.

---

## 📋 Requirements

- An iPhone on iOS 17 or later with the bug still present (proven on iOS 27.0.1, build 24A446, iPhone 17 Pro Max)
- A **paid** Apple Developer certificate. Free Apple ID certificates cannot carry the Siri entitlement, and without it every XPC message fails with `NSCocoaErrorDomain 4097`
- A provisioning profile that authorizes `com.apple.developer.siri`, with the app bundle ID matching the profile App ID exactly

---

## 🚀 Installation

1. Download the `.ipa` from the [latest release](https://github.com/c12n/hotd0g-pwnd/releases/latest). It is unsigned, with `entitlements-siri.plist` already applied.
2. Sign it with your paid certificate and a Siri-authorized profile. Keep the custom entitlements, and set the bundle ID to your profile App ID if your signer does not do it for you.
3. Install directly on the Home Screen (not inside a container app), open hotd0g, and tap **Pwn this iPhone**.

### Building from source

Open `poc/hotd0g.xcodeproj` in Xcode, pick your signing team, and build. The app target is `hotd0g` (bundle `com.c12n.hotd0g`), iOS 17+. Add the Siri capability to your App ID and regenerate the profile before archiving, or the daemon will reject the connection at runtime.

---

## ❓ FAQ

**Every message fails with 4097. Is the bug patched?**
Almost certainly not. That is the signing rejection. Check the log: `siri=0` means the entitlement was stripped. `siri=1` with 4097 usually means the bundle ID does not match the provisioning profile App ID. The in-app signing guide walks through it.

**Does it jailbreak my phone?**
No. It is a sandbox escape proof that runs inside one app, per launch. Nothing persists, nothing is installed system-wide, and rebooting or deleting the app ends it.

**Does it read my photos or files?**
No. It lists the Media root directory names and count to prove reach, reads no file contents, and writes nothing.

**When will it stop working?**
When Apple patches the missing check in `siriactionsd`, most likely in a point release. The check history in the app will show the first failing run.

---

## ⚖️ License and credit

GPL-3.0, see [LICENSE](LICENSE). The escape and shim are by Simon Münch ([lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)). Checker UI and iOS 27 connection fixes by c12n Apps. Copyright (c) 2026 c12n Apps for the additions in this repo; upstream code keeps its original copyright.
