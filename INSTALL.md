# Install and update Talos

Check the installed package and signing certificate before choosing a download.
The stable public channel is awaiting its first installer.

## Test the legacy package

[Debug 46 (6.0.0-beta.13)](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/releases/tag/v6.0.0-beta.13)
is the public test preview for `com.sammy.sbatterytweaks.screenpd`, version
code 46. It can update an older compatible build, such as the documented
Debug 39, when the package and signer match.

1. [Download Debug 46](https://raw.githubusercontent.com/brenopoubel0324/TalosBatteryControl-Releases/30be53492d9ae7af09e89dc4f6311eece323a9cd/Talos-6.0.0-beta.13-debug.apk).
2. Compare the download against the published [SHA-256 checksum](https://raw.githubusercontent.com/brenopoubel0324/TalosBatteryControl-Releases/30be53492d9ae7af09e89dc4f6311eece323a9cd/SHA256SUMS.txt).
3. To keep your settings, install over the compatible older build. If Android
   rejects the update, leave the existing installation in place and check its
   package, signer and version code.

Android asks for installation approval. In Debug 46, **Settings → About**
can check for and verify compatible offers from the [legacy test channel](channels/debug.json).

## Keep or migrate to the new package

`app.talos.batterycontrol` is the new package under private testing. Android
keeps its data separate from the legacy package. Keep your installed app and
its data if you already use the new package. For a planned migration, export
settings from the older app if it offers export, then check profiles, schedules
and widgets in the new installation before retiring the older one.

[Compatibility and support](README.md) · [Release history](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/releases)
