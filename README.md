<p align="center"><img src="assets/icon.png" width="110" alt="Wink icon"></p>

<h1 align="center">Wink — Egg Cook Timer</h1>

<p align="center">A simple, friendly egg timer for Android. Choose the egg size, how done you want it, and the water temperature, and Wink works out the cooking time.</p>

<p align="center"><img src="promo.gif" width="720" alt="Wink promo"></p>

<p align="center"><a href="assets/promo.mp4">Watch the video</a></p>

> This is a public showcase. The source code is kept in a private repository; see [Source code](#source-code).

**[Live demo](https://wink-egg-timer.vercel.app)**

## Highlights

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Features

- **Smart cooking time.** The time is worked out from egg size (S ~42 g, M ~49 g, L ~56 g, XL ~63 g), doneness (soft, medium or hard) and water temperature.
- **Manual mode.** Turn off *Auto* and set the time yourself with a ruler picker.
- **One-tap timer.** Start, stop and reset, with an animated egg and a ticking countdown.
- **Alerts.** Sound, vibration and a local notification when the eggs are ready.
- **Onboarding.** A liquid-swipe walkthrough and an animated splash screen.
- **23 languages,** including right-to-left Arabic, switchable in Settings.
- **Ads.** Supported by ads, which fall back gracefully when the device is offline.

## Screenshots

<p>
<img src="assets/screenshots/01-home.png" width="230" alt="Timer">
<img src="assets/screenshots/02-timer-settings.png" width="230" alt="Timer settings">
<img src="assets/screenshots/03-language.png" width="230" alt="Language picker">
</p>

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart) |
| State | Provider, shared_preferences |
| Alerts | flutter_local_notifications, audioplayers, vibration |
| UI and motion | liquid_swipe, animate_do, figma_squircle, video_player |
| Localization | flutter_localizations, intl (23 languages) |
| Monetization | Google Mobile Ads, connectivity_plus |
| Platform | Android |

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The code lives in a private repository. Access can be provided on request for hiring or review purposes.

<img src="assets/source/private-repo.png" width="720" alt="Private repository on GitHub">

## Author

**Alvin Ahmad** — [github.com/qalvinahmad](https://github.com/qalvinahmad)
