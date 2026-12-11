# Flutter Dart starter: Pharmacy Pickup Identity Check

> Confirm the collector of a controlled prescription.

**Engine:** Flutter plugin, on device  
**Deployment:** Offline on device  
**Language:** Dart  
**SDK repo:** [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter)

## Run it

1. Run `flutter pub get`.
2. Point the `face_recognition_sdk` path dependency at the plugin.
3. Run `flutter run` on an Android or iOS device.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (Dart)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `lib/main.dart`
- `lib/checker.dart`
- `pubspec.yaml`

## About the use case

Pharmacies must confirm identity before handing over restricted medicines. Use the check as one step in the workflow, not the only one.

Reference: [Face-Recognition-SDK-Flutter on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) for the engine, and the [FaceOnLive organization](https://github.com/FaceOnLive) for other SDKs.
