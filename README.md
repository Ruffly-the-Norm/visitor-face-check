# Care home visitor log (1:1 verify)

Compares a live capture with one reference photo for the visitor and says pass or fail, with the reason.

## Decisions

**Everything runs on the device.** Records which approved visitors came and went without anyone writing in a book. A phone at the reception should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** Both images go through `FaceDetector.detect`, each must contain exactly one face, the live one has to clear the liveness limit, and then the two templates are compared with `FaceDetector.similarity`. Liveness is checked before the match on purpose, so a spoof never gets a similarity score.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.80 for matching and 0.50 for liveness are where I started.

**Residents' families are not technical. Make the screen large, slow and forgiving.**

## Setup

1. `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Deploy to a phone, not an emulator.
5. Pick a reference photo and a live photo; the result shows up under the buttons.

## Credit and related

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
