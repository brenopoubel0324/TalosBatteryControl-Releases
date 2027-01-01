# Talos Battery Control

Battery monitoring and charging controls for supported Samsung Galaxy devices.
Talos brings battery readings and supported charging settings into one place. It helps answer three questions. What is happening now? Which setting can I change on this device? What evidence would show that the change worked?

[Availability](#availability) · [Explore the interface](#charging-and-pause-requests) · [Existing installations](INSTALL.md)

## Charging and pause requests

<p>
  <img src="screenshots/charging.png" width="41%" alt="English light theme showing charging allowed and simulated power flowing into the battery">
  <img src="screenshots/pause-request.png" width="41%" alt="Portuguese dark theme showing a pause request awaiting confirmation while power still flows into the battery">
</p>

The left example shows charging allowed. On the right, the user has requested a pause, yet the reading still shows energy entering the battery. Talos keeps the request visible until the outcome can be checked. The user can withdraw the request.

*Independent development previews with simulated readings and access.*

## Availability

Public testing has ended. Talos is in private development. There is no public installer or update available.

Already using Talos? Keep your current installation and its data. [Read the guidance for existing installations](INSTALL.md).

## Compatibility

Battery temperature and power estimates do not need Shevery or Shizuku. Changing
charging settings requires the appropriate access and Samsung firmware support.
An emulator cannot confirm the electrical effects of Samsung charging controls.

## Reading the dashboard

<img src="screenshots/home-preview39.png" width="320" alt="Talos home screen with simulated battery readings">

*Android/Robolectric preview from Debug 39. The values are simulated and the interface may differ from the current test build.*

| Engineering question | How I evaluate it |
| --- | --- |
| Can the user read battery information without control access? | Check the display independently of the permission needed to change a setting. |
| Did a charging setting take effect? | Compare the requested state with a fresh reading on compatible firmware. A successful tap alone cannot establish an electrical effect. |
| Did the change save energy? | Compare matched discharge intervals and record conditions. A temperature change or a shorter wake lock alone is inconclusive. |

[Try the battery comparison](https://brenopoubel0324.github.io/agent-engineering-playbook/) in the **Battery** tab. The independent browser example uses synthetic data. It does not connect to Talos or inspect your device.

Named after Talos, the bronze guardian of Crete.

## Finding a thermal setting on a tablet

Search for *temperature* on a tablet and the results stay visible while you inspect a setting. Here, **Wired charging** is selected. Both wired and wireless charging currently use the general limits. You can see which rules apply before opening either profile.

![English tablet settings with temperature search results on the left and the wired charging profile highlighted on the right](screenshots/thermal-tablet.png)

*Android development preview with simulated state at 1024 × 768 dp. Checking whether a device actually applies these limits requires separate wired and wireless tests on supported hardware.*

## Update channels

This page documents the app and keeps its update channels available.
The [test channel](channels/debug.json) and [stable channel](channels/stable.json)
currently offer no update. Application source and development history remain
private.

## Support and notices

[Report an issue](https://github.com/brenopoubel0324/TalosBatteryControl-Releases/issues).
Please avoid personal information in screenshots or diagnostics.
[Terms](TERMS.md) · [Third-party notices](licenses/NOTICE.txt).
