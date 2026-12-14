# Agent banking POS (step-up check)

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Asks a customer for a face check only when a risk rule fires, so most sessions are never interrupted. A village banking agent confirms a customer on the handset before paying out cash.

> Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Features

- Readable risk rules in plain Kotlin
- State machine: idle, need face, checking, cleared, blocked
- A match for someone else is a block
- Works with any sign-in you already have

## Quick start

- **SDK:** `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Sync Gradle in Android Studio (JDK 17).
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same customer |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same customer can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `RiskRules.kt`
- `StepUpViewModel.kt`
- `Ui.kt`

## Roadmap

- [x] Readable risk rules in plain Kotlin
- [ ] Load rules from a JSON file so they can change without a release
- [ ] Add a velocity rule (too many events per hour)
- [ ] Log rule hits for tuning
- [ ] Unit tests for each rule

## Related

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.

## License

MIT. See `LICENSE`.
