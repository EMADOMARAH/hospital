# Hospital bed reservations

A Flutter prototype with separate workflows for people seeking a bed and hospitals managing availability.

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
