# Talos Battery Control

Battery monitoring and charging controls for supported Samsung Galaxy devices.
Named after Talos, the bronze guardian of Crete.

## Which version to use

| Channel | Availability |
| --- | --- |
| **Stable for everyday use** | The first stable public installer is pending. |
| **Public test preview for the legacy package** | [Debug 46 (6.0.0-beta.13)](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/releases/tag/v6.0.0-beta.13). Use this preview for the legacy package `com.sammy.sbatterytweaks.screenpd` with a compatible signing certificate. |
| **Talos with its own package** | `app.talos.batterycontrol` is in private testing. If you already use this package, keep your current installation. |

## Installation

The two packages install as separate apps on Android.
See the [installation guide](INSTALL.md) for downloads, update compatibility
and what to check before a migration. Use [Releases](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/releases)
for the history of published previews.

## Compatibility

Battery temperature and power estimates do not need Shevery or Shizuku. Changing
charging settings requires the appropriate access and Samsung firmware support.
An emulator cannot confirm the electrical effects of Samsung charging controls.

![Home preview](screenshots/home-preview39.png)

Android/Robolectric rendering from Debug39 with simulated readings, not a physical
Samsung capture.

## Update channels

This public catalog contains downloads, product documentation and update metadata.
The [test channel](channels/debug.json) and [stable channel](channels/stable.json)
are used by the app's updater. Application source and development history remain
private.

## Support and notices

[Report an issue](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/issues).
Please avoid personal information in screenshots or diagnostics.
[Terms](TERMS.md) · [Third-party notices](licenses/NOTICE.txt).
