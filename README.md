# Rodify

**An automotive browsing UI built with Flutter and Dart.** Explore new and used cars, auto parts, and maintenance services through a dark interface with onboarding, detail pages, and bottom navigation.

[Quick start](#quick-start) · [Demo walkthrough](#demo-walkthrough) · [Source map](#source-map)

## What you can explore

| Area | Implemented experience |
| --- | --- |
| Onboarding | Introductory slides leading to the login screen |
| Cars | New/Used catalog toggle, image cards, and vehicle details |
| Auto parts | A dedicated browsing section |
| Maintenance | Service categories, prices, detail sheets, and confirmation feedback |
| Account UI | Login, sign-up, and profile screens |

**Project scope:** this is a UI prototype using bundled assets and local sample data. The login button navigates directly to the home screen; it does not authenticate an account. Service confirmations show UI feedback, without creating a server-side booking. Use sample values when exploring the forms.

## Stack

- Flutter Material widgets and Dart (`^3.5.3` in `pubspec.yaml`).
- `google_nav_bar` for the main navigation.
- Bundled car, parts, and onboarding images declared in `pubspec.yaml`.

The repository is named **Rodify**; some UI labels use **Roadify**, and the Dart package is `car_system`.

## Quick start

Install Flutter with a Dart version compatible with the manifest, Git, and Chrome for the web demo.

```bash
git clone https://github.com/omarsaidkamel/Rodify.git
cd Rodify
flutter doctor
flutter pub get
flutter run -d chrome
```

For an emulator or connected phone, configure the platform toolchain, run `flutter devices`, then select the device with `flutter run -d DEVICE_ID` (replace `DEVICE_ID` with an ID from that list). Platform folders are included, but their presence alone does not establish that every platform has been tested.

## Demo walkthrough

1. Move through the onboarding slides and open the login screen.
2. Press **Login** to enter the local demo; no real account is required.
3. In **Cars**, switch between **New** and **Used**, then open a vehicle card.
4. Explore **Auto Parts** through the bottom navigation.
5. Open **Maintenance → Cleaning → Exterior Hand Wash**. The sample price is `50EGP`; **Confirm Service** closes the sheet and displays confirmation feedback.
6. Open **Profile** to explore the account layout.

## Source map

| Path | Responsibility |
| --- | --- |
| [`lib/main.dart`](lib/main.dart) | App entry point |
| [`lib/onboarding_screen.dart`](lib/onboarding_screen.dart) | Introductory flow |
| [`lib/login_screen.dart`](lib/login_screen.dart) | Login UI and demo navigation |
| [`lib/home_page.dart`](lib/home_page.dart) | Four main sections |
| [`lib/CarScreens/`](lib/CarScreens/) | Car catalog and details |
| [`lib/AutoPartScreens/`](lib/AutoPartScreens/) | Auto-parts screens |
| [`lib/maintenance_screen.dart`](lib/maintenance_screen.dart) | Local service catalog |
| [`lib/data/`](lib/data/) | Sample catalog data |
| [`assets/`](assets/) | Bundled visual assets |

## Development checks

```bash
flutter analyze
```

No automated test suite is currently checked in. The commands above describe the source layout and intended local workflow; they are not a claim that a fresh build or device test has passed.

## Visual assets

The repository contains product photos and onboarding artwork, but no identified app screenshots. Those assets are used by the app and are not presented here as screenshots. A useful next addition is a capture of the car catalog, vehicle details, and maintenance sheet from a running build.
