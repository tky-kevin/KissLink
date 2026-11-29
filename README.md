# KissLink

**Tap two Android phones back-to-back to send files, photos, and contact cards — no
account, no internet, no Wi-Fi password.**

[![CI](https://github.com/tky-kevin/KissLink/actions/workflows/ci.yml/badge.svg)](https://github.com/tky-kevin/KissLink/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![minSdk 29](https://img.shields.io/badge/minSdk-29-3ddc84?logo=android&logoColor=white)](https://developer.android.com/)
[![Download APK](https://img.shields.io/badge/download-latest%20APK-2ea44f)](https://github.com/tky-kevin/KissLink/releases/latest)

**[⬇ Download the latest APK](https://github.com/tky-kevin/KissLink/releases/latest)** ·
Android 10+ · ~5 MB

KissLink is a peer-to-peer sharing app for Android. Two phones touch, and a **NFC**
handshake starts pairing; **BLE** swaps the connection credentials out-of-band; a
**Wi-Fi Direct** group then carries the transfer at local-network speed over TCP. The
whole handshake is silent — no "Join network?" dialog, no manual hotspot setup, no
server in the middle.

![KissLink pairing pipeline](docs/architecture.svg)

## Features

- **Back-to-back tap to connect** — one tap pairs, and either side can start sending.
  Repeat sends are supported without re-pairing.
- **Send anything** — files, photos, or a contact card (vCard with embedded avatar) that
  the receiver can save straight to Contacts.
- **Share-sheet target** — share from any app into KissLink; items queue in the send list
  until you tap the other phone.
- **Live transfer UI** — ring progress around the peer avatar, transfer speed, NFC ripple
  standby animation, and a card-fly animation for contact cards.
- **History** — every sent and received item is recorded locally in Room.
- **Pre-flight checks** — Bluetooth, Wi-Fi, NFC, and permissions are verified before
  pairing, with a direct prompt for whatever is missing.
- **Interruptible and recoverable** — each stage (NFC / BLE / Wi-Fi Direct) is tappable to
  cancel and retry, every stage has a timeout, and interrupted transfers can resume.

<!-- Screenshots captured on a Pixel-class device; status bar cropped. -->
## Screenshots

| Home | Transferring | Complete |
|:---:|:---:|:---:|
| <img src="docs/screenshots/home.jpg" width="240" alt="Home screen with the NFC standby ripple"> | <img src="docs/screenshots/transfer.jpg" width="240" alt="Transfer in progress at 35 MB/s with ring progress"> | <img src="docs/screenshots/complete.jpg" width="240" alt="Transfer complete with confetti animation"> |

## How it works

| Stage | Transport | What happens |
|---|---|---|
| 1. Tap | NFC (HCE + reader) | Exchange a short pairing token: session nonce, direction, and Group Owner intent. |
| 2. Side-channel | BLE GATT | Swap the Wi-Fi Direct group credential without either phone leaving the app. |
| 3. Group | Wi-Fi Direct | Elect a Group Owner by band capability, create the group, and have the client join silently. |
| 4. Transfer | TCP over the P2P interface | Full-duplex framed chunks with CRC32 per chunk and heartbeat liveness. |

The Group Owner writes the SSID/passphrase into a `WifiP2pConfig` and calls
`connect()` programmatically, so Android never shows its Wi-Fi pairing sheet. The
pairing token separates *identity* (nonce + GO intent, replayed over both NFC and BLE)
from the *payload* (credential, only sent after the BLE link is up), which stops a stale
token from hijacking a later session.

## Under the hood

- **One session owner.** `SessionManager` is the single writer of session state; the UI
  renders immutable `SessionState` snapshots instead of racing background threads.
- **Foreground transfer service.** `FileTransferService` owns the socket, the wake lock,
  and the notification, so a transfer survives the screen going off.
- **Resumable, but not accidentally.** Transfer progress is persisted; a user-cancelled
  transfer explicitly drops its resume state so the next pairing starts clean.
- **Bounded waits everywhere.** Socket establishment, BLE connect, and each pairing stage
  have their own timeout, so a failed tap never leaves the app stuck.
- **Six Gradle modules.** `app`, `core:domain`, `core:data`, `feature:pairing`,
  `feature:transfer`, `feature:home` — Clean Architecture boundaries enforced by module
  dependencies rather than package conventions.
- **A real quality gate.** ktlint + Spotless, Android Lint, JVM tests, and a debug build
  run on every push and pull request; a separate workflow publishes the signed release
  APK.

## Tech stack

| | |
|---|---|
| Language | Java (core, UI) + Kotlin / Jetpack Compose (central animation) |
| UI | Single-activity host, View + Material Components, Compose interop |
| Data | Room (transfer history), SharedPreferences |
| DI | Hilt |
| Networking | `WifiP2pManager`, BLE GATT, TCP sockets |
| Build | AGP 9.2.1, Gradle 9.5.1, Kotlin 2.2.10, Compose 1.7.5, minSdk 29 / target 34 |
| CI | GitHub Actions — lint, tests, debug build, signed release APK |

## Project structure

```
KissLink/
├── app/                  # application host, DI graph, navigation glue
├── core/
│   ├── domain/           # session state, transfer models, diagnostics
│   └── data/             # Room database, DAO, repository
├── feature/
│   ├── pairing/          # NFC (HCE + reader), BLE GATT, pairing coordinator
│   ├── transfer/         # foreground service, PeerConnection, session manager
│   └── home/             # home screen, view model, send list, settings
└── docs/                 # architecture guide, ADRs, lessons learned
```

## Build

The repo ships a Gradle wrapper. Use **JDK 21** — newer system JDKs are incompatible with
the Android Gradle Plugin, so point `JAVA_HOME` at one (Android Studio's bundled JBR
works):

```bash
export JAVA_HOME="/path/to/jdk-21"      # Windows: set JAVA_HOME=C:\path\to\jdk-21

./gradlew :app:assembleDebug            # debug APK
./gradlew :app:installDebug             # install on a connected device
./gradlew :app:assembleRelease          # installable release APK
```

Outputs: `app/build/outputs/apk/debug/app-debug.apk` and
`app/build/outputs/apk/release/app-release.apk`. Opening the project in Android Studio
also works.

> The release APK is signed with the Android debug key so it can be installed directly.
> Replace it with a real upload key before publishing to Google Play.

## Permissions

NFC + HCE, Bluetooth (advertise / connect / scan), Wi-Fi and Wi-Fi Direct (plus nearby
devices / location on older APIs), foreground service (`connectedDevice` / `dataSync`),
wake lock, notifications, and scoped media access for file and photo picking.

> On aggressive OEM builds (MIUI, One UI), disable battery optimisation or enable
> autostart for KissLink so the foreground service is not killed while the tap briefly
> backgrounds the app.

## Known issues

See [docs/LESSONS_LEARNED.md](docs/LESSONS_LEARNED.md) (chapter 7) for the current list of
limitations and pending work. Design notes live in
[docs/ARCHITECTURE_GUIDE.md](docs/ARCHITECTURE_GUIDE.md) and
[`docs/adr/`](docs/adr/).

## License

[MIT](LICENSE).
