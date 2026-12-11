# Notes on Fraud Prevention and Account Takeover Protection, built with Flutter Dart

Step up authentication with a face check when a login or payment looks risky.

Start here if you need fraud prevention and account takeover protection in a Flutter (Dart) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## Where this fits

A step-up check should run only when a login or payment looks risky. Decide the risk rule on your backend and open this capture page only when that rule fires.

## Key features

- Step-up face verification for risky logins
- Liveness check before high-value payments
- Reducing account takeover from stolen credentials
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter), written in Dart
- Includes starter Dart source files for the app

## What you need

- Flutter SDK
- An Android or iOS test device
- The FaceOnLive Flutter plugin from its repository

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-Flutter releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter).
4. Open the project in VS Code or Android Studio with the Flutter extension and run it on a test device.

Tip: Run `flutter doctor` before you start so missing toolchains show up early.

## What's inside

```
face-fraud-prevention-flutter/
├── README.md
├── .gitignore
├── lib/main.dart
├── lib/verification_service.dart
└── pubspec.yaml
```

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Built to explore on-premise and on-device face checks. It is not hardened for production, so review the security notes before you ship.
