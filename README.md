<img src="assets/Banner_01.jpg" alt="KM Studio cover featuring the desktop app and a Kindle" width="100%">

# KM Studio | Kindle Manga Converter

**Free manga and comic converter for Kindle & other e-readers**

KM Studio is a free, closed-source desktop app for preparing manga and comics for Kindle and other e-readers. The native macOS and Windows apps use the custom MangaCore conversion engine to turn supported books and comic archives into files ready to transfer to a reader. Current version: **1.1.3 (build 42)** — [release notes](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases/tag/v1.1.3).

[Download](#download) · [Screenshots](#screenshots) · [Formats](#supported-formats) · [Installation](#installation) · [Updates](#application-updates) · [Support](#support-the-project)

## Download

Official downloads, release notes and SHA-256 checksums are hosted on [GitHub Releases](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases). Verify every download against `SHA256SUMS.txt` attached to the release before installing.

| Platform | Processor | Download | Size | Minimum OS | Type |
| --- | --- | --- | --- | --- | --- |
| macOS | Apple Silicon & Intel | [KM-Studio-1.1.3-macOS-Universal.dmg](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases/download/v1.1.3/KM-Studio-1.1.3-macOS-Universal.dmg) | 10 638 018 B (10.1 MiB) | macOS 15.1 | Universal DMG (app + MTP helper) |
| Windows | Intel & AMD (x64) | [KM-Studio-1.1.3-Windows-x64.zip](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases/download/v1.1.3/KM-Studio-1.1.3-Windows-x64.zip) | 79 982 857 B (76.3 MiB) | Windows 11 24H2 | Portable ZIP, self-contained |
| Windows | ARM64 / Snapdragon | [KM-Studio-1.1.3-Windows-ARM64.zip](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases/download/v1.1.3/KM-Studio-1.1.3-Windows-ARM64.zip) | 77 229 262 B (73.7 MiB) | Windows 11 24H2 | Portable ZIP, self-contained |

Windows builds are **self-contained**: the .NET runtime, the native engine, the Swift runtime,
PDFium and the VC++ runtime ship inside the archive, so no separate .NET installation is needed
and the app must never ask you to download a .NET Desktop Runtime.

**Signing status (honest):** the macOS bundle is ad-hoc signed (no Developer ID certificate and no notarization); the Windows portable builds are unsigned (no Authenticode certificate). First-launch steps for Gatekeeper/SmartScreen are described in [INSTALL.md](INSTALL.md). The update feed is signed with a production Ed25519 key whose public part is pinned into both apps.

## Screenshots

English interface, final 1.0.0 build, window reference 1580 × 1820 px at Retina 2× (aspect 79:91):

| Dark | Light |
| --- | --- |
| ![macOS dark, books and live transfer queue](assets/screenshots/macos-dark-main.png) | ![macOS light, books and completed transfer](assets/screenshots/macos-light-main.png) |
| ![macOS dark, Kindle settings](assets/screenshots/macos-dark-settings.png) | ![macOS light, Kindle settings](assets/screenshots/macos-light-settings.png) |

## Key features

- Native macOS and Windows apps with the custom MangaCore conversion engine.
- Batch conversion and export to eight formats.
- Image optimization for the target device, and original JPEG preservation without recompression in supported modes.
- Seven Kindle device profiles with screen specifications and format recommendations; custom Kindle settings.
- Reading-order editor with left-to-right and right-to-left support, cover handling and metadata.
- Direct Kindle transfer over USB (MTP), with a transfer queue, optional transfer-after-conversion and transfer history.
- Light and dark themes; resizable window (approved 790 × 910 pt envelope) with remembered size and position.
- Signed update feed (Ed25519) with an in-app update dialog and honest error reporting.
- Local processing with no telemetry. Free to use; every feature is available without donating.

**Interface languages**  
English, Russian, Japanese, German, French, Spanish, and Portuguese (Brazil).

## How to convert manga and comics for Kindle

1. Open KM Studio on macOS or Windows and add your CBZ manga or comic archive.
2. Choose your Kindle profile and export as AZW3 for USB transfer or EPUB for [Send to Kindle](https://www.amazon.com/sendtokindle).
3. Transfer the exported book to your Kindle and open it from your library.

## Supported formats

| Format | Input | Output |
| --- | --- | --- |
| PDF | Yes | Yes |
| EPUB | Yes | Yes |
| KEPUB | Yes | Yes |
| AZW3 / KF8 | Yes | Yes |
| MOBI | Yes | Yes |
| CBZ | Yes | Yes |
| CB7 | Yes | Yes |
| CBT | Yes | Yes |

KM Studio is designed for image-based manga and comics. Support depends on how each file is structured. DRM-protected files and books that rely on complex reflowable text layouts are unsupported.

## Image processing and Kindle optimization

- Per-device page sizing and rendering based on the selected Kindle profile (screen resolution, color/grayscale, margin handling).
- Quality-controlled recompression for processed exports; a "No compression" mode preserves original JPEG pages byte-for-byte where the format allows it.
- Cover extraction and embedding, series/title metadata, and reading-direction aware page order.
- Batch mode converts whole folders/archives of chapters into multi-part books ready for the reader.

## System requirements

| Operating system | Minimum version (declared) | Architectures | Verified by the project |
| --- | --- | --- | --- |
| macOS | 15.1 | Apple Silicon & Intel (one Universal build) | macOS 26.6.2 / Apple Silicon: build, install, conversion of real collections, MTP transfer to a Kindle Paperwhite. Intel slice is built and packaged; native Intel hardware run is not yet verified. |
| Windows | 11 24H2 | x64 and ARM64 (separate portable builds) | Windows 11 ARM64 25H2: native build, launch, conversion, UI acceptance. x64 build passed architecture gates and an emulated launch on the ARM64 test VM; native x64 hardware run is not yet verified. |

Windows 10 consumer editions are not supported by the .NET 10 runtime used by the app. Earlier Windows 11 releases may run the app but are outside the declared support floor.

## Installation

### macOS

Download the Universal DMG, verify the SHA-256, open it and drag **KM Studio.app** to `/Applications`. Because the build is not notarized, Gatekeeper may require an explicit approval on first launch (right-click → Open, or System Settings → Privacy & Security → Open Anyway). Full steps: [INSTALL.md](INSTALL.md).

### Windows

Download the ZIP matching your processor, verify the SHA-256, extract it to a permanent folder (e.g. `C:\Apps\KM Studio`) and run `KMStudio.exe` (or `Launch.bat`). The app is portable: no installer, no registry changes; settings live in `%APPDATA%\KindleManga`. SmartScreen may warn about an unsigned publisher — choose "More info → Run" only if you downloaded from the official release page and verified the checksum. Full steps: [INSTALL.md](INSTALL.md).

## Application updates

KM Studio checks a signed update feed for newer versions and selects the matching download for your platform and processor architecture:

`https://raw.githubusercontent.com/Ilarionlk/KM-Studio-Kindle-Manga/main/releases.json`

Every feed payload is verified with an Ed25519 signature against a public key pinned into the app, and the artifact SHA-256 is checked before an update is offered. A missing feed or a failed verification is reported as an error, never as "up to date". Automatic checks are throttled to once per 24 hours and can be disabled. Updates can be downloaded and installed from inside the app: the update window shows progress, checks the downloaded file's SHA-256 against the signed feed, replaces the app, and restarts it. If an install fails, the window says so and offers a manual download. The in-app update from the official 1.1.2 (build 41) to 1.1.3 (build 42) was checked live through the published feed on macOS and on Windows ARM64, with settings preserved; conversion after the update was checked on both platforms.

## Known limitations

- No Developer ID notarization (macOS) and no Authenticode signature (Windows) in 1.1.3; first-launch approval is required (see INSTALL.md).
- Native Intel Mac and native x64 Windows runs are not yet hardware-verified; Windows Kindle transfer QA is pending (test-environment USB limitation). macOS MTP transfer is verified with a real Kindle.
- Windows display scaling above 100% was not exercised in the test VM.
- DRM-protected and complex reflowable-text books are unsupported by design.
- The reading-order list is text-only; covers are shown in the Preview sheet.

## Privacy

KM Studio processes and converts files locally on your device. It does not use telemetry or upload books to a remote server for conversion. The only network contacts are the signed update check/download and external links opened in your browser. Details: [PRIVACY.md](PRIVACY.md).

## Bug reports and feature requests

Search [existing issues](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/issues) before opening a [bug report or feature request](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/issues/new/choose). GitHub Issues are public. Include only material you have permission to share.

## Third-party licenses

[Third-party notices and license materials](third-party-licenses/README.md) are included with the release and in every distribution bundle (`THIRD_PARTY_NOTICES.md`, `LICENSES/`, SPDX/CycloneDX SBOMs). The LGPL-2.1 components (libmtp, libusb) ship with a relink kit so you can rebuild and relink the helper yourself. KM Studio's own source code is not published.

## Support the project

KM Studio is free to use. Donations are optional and help support ongoing development. Every feature is available without donating.

[Support on Boosty](https://boosty.to/ilarionlk/donate) · [Support on Lava.top](https://app.lava.top/ilarion?donate=open)

## Trademark disclaimer

KM Studio is an independent application. It is not affiliated with or endorsed by Amazon, Kobo, or any other e-reader manufacturer. Kindle, Kobo, and other product names are used to identify the respective devices and formats. All trademarks belong to their respective owners.