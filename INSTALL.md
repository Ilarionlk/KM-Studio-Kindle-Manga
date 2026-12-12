# Installing KM Studio 1.1.0

## macOS (Universal: Apple Silicon and Intel)

1. Download `KM-Studio-1.1.0-macOS-Universal.dmg` from the [v1.1.0 release](https://github.com/Ilarionlk/KM-Studio-Kindle-Manga/releases/tag/v1.1.0).
2. Verify the checksum: `shasum -a 256 KM-Studio-1.1.0-macOS-Universal.dmg` and compare with `SHA256SUMS.txt` on the release page.
3. Open the DMG and drag **KM Studio.app** into `/Applications`. If an older KM Studio (or Kindle Manga) is installed, replace it; user settings and libraries are preserved (they live outside the bundle, in `~/Library/Application Support` / `UserDefaults` for the same bundle identifier).
4. First launch: the release candidate is **ad-hoc signed, not notarized**. macOS Gatekeeper may say the app cannot be opened. Approve it explicitly:
   - right-click (Control-click) the app → **Open** → **Open** in the dialog; or
   - System Settings → **Privacy & Security** → scroll to the KM Studio message → **Open Anyway**.
   Do not disable Gatekeeper globally.
5. Requires macOS 15.1 or later. Verified on macOS 26.6.2 (Apple Silicon); the Intel slice is included but not yet exercised on native Intel hardware.

Updates: the app checks the signed feed `https://raw.githubusercontent.com/Ilarionlk/KM-Studio-Kindle-Manga/main/releases.json` at most once per 24 h (can be disabled). When an update is offered, the update window can download and install it inside the app; settings are preserved. If that fails, download the DMG from the release page and replace the app bundle as above.

## Windows (x64 or ARM64 portable)

1. Download `KM-Studio-1.1.0-Windows-x64.zip` (Intel/AMD PCs) or `KM-Studio-1.1.0-Windows-ARM64.zip` (ARM64 PCs, e.g. Snapdragon laptops).
2. Verify: `certutil -hashfile KM-Studio-1.1.0-Windows-x64.zip SHA256` (or `Get-FileHash`) and compare with `SHA256SUMS.txt`.
3. Extract the zip to a permanent folder, e.g. `C:\Apps\KM Studio`. Keep the folder contents together — the app is self-contained (.NET runtime, engine DLL, Swift runtime, PDFium and VC++ runtime files are app-local; no installer, no VC++ redist, no registry changes).
4. Run `KMStudio.exe` (or `Launch.bat`). Windows SmartScreen may warn about an unrecognized publisher because the release candidate is unsigned: choose **More info → Run** only if you downloaded from the official release page and verified the checksum.
5. Requires Windows 11 24H2 or later (x64 or ARM64). Verified on Windows 11 ARM64 25H2; native x64 hardware run is pending (the x64 build passed architecture gates and an emulated launch).
6. Settings and history live in `%APPDATA%\KindleManga`; deleting the app folder does not delete them. To move the app, move the folder and update any shortcuts.

Updates: same signed feed as macOS; the app selects the artifact matching your architecture. The update window can download and install the new version inside the app. If that fails, extract the new zip to a fresh folder manually; settings are preserved.

## Kindle transfer

Connect the Kindle over USB; the app detects it via MTP (macOS helper / Windows MTP stack). On Windows, physical-device transfer QA is still pending in this release (test-environment limitation); macOS transfer is verified with a Kindle Paperwhite.

## Uninstall

macOS: delete `/Applications/KM Studio.app`. Windows: delete the app folder. Optionally remove `%APPDATA%\KindleManga` (Windows) or the app's Application Support/UserDefaults entries (macOS) to erase settings.