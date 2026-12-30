<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Space icon"></p>

<h1 align="center">Deskito Space</h1>

<p align="center"><strong>Walk through a space with your phone and get a 2D floor plan and a branded 360° tour in a single HTML file.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/space/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/space?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/space">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito Space running on Windows"></p>

Deskito Space builds a 2D floor plan and a 360° virtual tour while you walk through a home, office or job site with an Android phone. Refine the plan, add notes and your branding, then export one standalone HTML file that clients open in any browser, with no app, no subscription and no server. Plans also export to SVG and DXF.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app; the exported tour never connects to a server. |
| **Your data** | On the device, in `.deskitospace` project files. |
| **Languages** | English and Italian, plus the guides in six languages |
| **Price** | Free for personal, educational and non-commercial use |

## Who it's for

- Real estate agents and property managers
- Builders, renovators and interior designers
- Facility managers documenting offices and plants
- Anyone who needs to share a space without uploading it to a platform

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/space/releases/latest/download/DeskitoSpace-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/space/releases/latest/download/DeskitoSpace-windows-x64-portable.zip) — unzip anywhere and run `Deskito Space.exe`. |
| **winget** | `winget install Deskito.Space` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoSpace) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/space/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Space on Android: home">
<img src="assets/02-editor.png" width="190" alt="Deskito Space on Android: editor">
<img src="assets/03-share.png" width="190" alt="Deskito Space on Android: share">
<img src="assets/04-brands.png" width="190" alt="Deskito Space on Android: brands">
</p>

<a id="features"></a>

## Features

### Walk, and the plan draws itself (Android)

- A live minimap grows as you move, showing detected walls, field of view and your path.
- Pause at key spots to capture guided 360° panoramas without leaving the walk.
- Phones without AR support are detected upfront and can still open, edit, brand and export projects.

### Editor

- Enter one true wall length to rescale the whole plan, square corners to 90° and name rooms.
- Pin notes to exact points in a photo, and pair before/after views in the same 360° sphere.
- Blur sensitive areas or faces with one tap or on-device face detection; originals stay untouched in the project.

### One file, your brand

- 6 tour templates with live preview and a file-size estimate, so the export fits email limits.
- Logo, colours, font style and contact buttons saved once.
- Floor plans to SVG and DXF for CAD viewers, and `.deskitospace` project files.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Space<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no network permission. The exported HTML tour contains everything it needs and never contacts any server.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Capture** | Android with ARCore support |
| **Tour export** | Single self-contained HTML file |
| **Plan export** | SVG, DXF |
| **Project format** | `.deskitospace` |

## On Windows

- Open, edit, brand and export `.deskitospace` projects captured on a phone.
- Capturing a walk needs a phone with AR support and is done on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoSpace`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to create a room or apartment floor plan by walking with your Android phone](docs/guides/en/create-room-or-apartment-floor-plan-by-walking.md)
- [How to share a 360° virtual tour and floor plan in a single file with no subscription](docs/guides/en/share-360-virtual-tour-floor-plan-in-single.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>How do I make a floor plan with my phone?</b></summary>

Start a walk in Deskito Space on an Android phone with AR support and move through the rooms: walls appear on the live minimap. Then square corners and enter one real wall length to rescale.

</details>

<details><summary><b>How do clients open the virtual tour?</b></summary>

You send one HTML file by email or chat. It opens in any browser, with no app, no account and no internet connection needed.

</details>

<details><summary><b>Can I export the plan to CAD?</b></summary>

Yes, as DXF (and SVG).

</details>

<details><summary><b>Can I add my logo?</b></summary>

Yes. Save logo, colours, font style and contact buttons once and apply them to every export, choosing from 6 templates.

</details>

<details><summary><b>Can I hide faces or private details?</b></summary>

Yes. Blur areas or detected faces with one tap; the original photos stay unchanged inside the project.

</details>

All 13 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Plan accuracy depends on the phone's AR tracking; check one known wall length to rescale the plan.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal, educational and non-commercial use. Business use requires a commercial license: see [LICENSE.md](LICENSE.md), the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Not offered in: United States. The free license does not cover use there.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Space is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
