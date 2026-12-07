# KM Studio — Privacy notice (1.0.0)

KM Studio is a local-first desktop application. This notice describes every category of data the app touches and every network contact it can make.

## What stays on your device

- **Your books and images.** Import, conversion, preview and export happen entirely on your computer. No book, page, cover or metadata is uploaded to any server for processing.
- **Settings and history.** Interface language, theme, window geometry, Kindle settings, conversion history and the transfer queue are stored locally (macOS: Application Support / UserDefaults for the app's bundle identifier; Windows: `%APPDATA%\KindleManga`).
- **Diagnostics.** The optional diagnostics export is written to a local file only when you trigger it from the menu. It contains engine-level technical information and no personal identifiers; it is never sent anywhere automatically.
- **Temporary workspaces.** Conversion workspaces are created in the OS temporary directory and removed after each operation (best-effort cleanup with retry; leftovers, if any, remain local and are never reported as a successful export).

## Network contacts (exhaustive list)

1. **Update check.** At most once per 24 hours (and on manual "Retry check"), the app fetches
   `https://raw.githubusercontent.com/Ilarionlk/KM-Studio/main/releases.json`
   over HTTPS. The request carries no account, no identifier and no book data. The payload is accepted only with a valid Ed25519 signature and matching artifact SHA-256. Automatic checks can be disabled in the app. Until the first release is published the feed returns HTTP 404; the app shows an honest "update server unavailable" error, never a fake "up to date".
2. **Update download.** If you choose "Download update", the artifact URL from the signed feed is opened/downloaded from GitHub Releases. Again: no personal data beyond the normal HTTPS request.
3. **External links.** Support/donation buttons and issue links open in your system browser; from that point the browser's own privacy terms apply.

There is **no telemetry, no analytics, no crash reporting service, no account system, no advertising and no cloud sync**.

## USB / Kindle transfer

Transfer talks to a physically connected Kindle over USB (MTP on macOS via the bundled helper, MTP on Windows). Book files are written to the device only when you start a transfer (or enable transfer-after-conversion). Device model and free-space information are read locally to display connection status.

## Third-party components

Bundled open-source components (see `THIRD_PARTY_NOTICES.md` / `LICENSES/`) perform local computation only; none of them opens network connections in this application.

## Contact

Privacy questions: open an issue at https://github.com/Ilarionlk/KM-Studio/issues (public — do not include personal data).