# Hospital bed reservations

A Flutter prototype with separate workflows for people seeking a bed and hospitals managing availability.

## Screen previews

These previews were reconstructed from the Flutter widgets and bundled assets. Spacing and typography may differ on a device.

| [User departments](lib/modules/User/user_home/user_home.dart) | [Hospital departments](lib/modules/Hospital/hospital_home/hospital_home.dart) |
| :---: | :---: |
| <img src="docs/screens/user_home.png" width="235" alt="User departments"> | <img src="docs/screens/hospital_home.png" width="235" alt="Hospital departments"> |

## How it works

Hospital accounts can add, edit and delete beds. The patient flow lists hospitals and offers a booking action. Dio sends reservation changes to the backend, including the action that ends a reservation.

**Flutter / Dart** · [dio_helper.dart](lib/network/remote/dio_helper.dart) · [hospital_beds.dart](lib/modules/Hospital/hospital_beds/hospital_beds.dart) · [show_beds.dart](lib/modules/User/show_beds/show_beds.dart) · [upcoming_screen.dart](lib/modules/User/upcoming/upcoming_screen.dart)

## Run locally

This repository contains the client. Point its network configuration at a compatible test service before using connected features.

Use a Flutter release that bundles Dart `>=2.7.0 <3.0.0`, as specified in [pubspec.yaml](pubspec.yaml). Run these commands from the project root with an emulator or device connected.

```sh
flutter pub get
flutter run
```

## Try it

Use a test server and fictional records. Add one bed as a hospital, book it as a user, then end the reservation. Compare the upcoming and history views after each change.
