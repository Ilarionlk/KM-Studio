# Third-party licenses — publication package (local preparation, stage 14)

This directory is the local staging area for the public repository's `third-party-licenses/`
folder. Nothing is published without the owner's explicit approval (stage 14 §7).

## What to upload at publication time

Source of truth: the regenerated 1.0.0 license materials in the project worktree
(`Support/licenses/out/<platform>/`, regenerated 08.12.2026 by
`Scripts/licenses/generate-notices.py` with the KM Studio 1.0.0 name/version from
`Resources/Info.plist`):

| Public path | Source |
| --- | --- |
| `third-party-licenses/README.md` | this index (replace the current placeholder) |
| `third-party-licenses/macOS/THIRD_PARTY_NOTICES.md` | `Support/licenses/out/mac-universal/THIRD_PARTY_NOTICES.md` |
| `third-party-licenses/macOS/LICENSES/*` | `Support/licenses/out/mac-universal/LICENSES/*` |
| `third-party-licenses/macOS/sbom.spdx.json`, `sbom.cdx.json`, `SHA256SUMS.txt` | same directory |
| `third-party-licenses/Windows-x64/…` | `Support/licenses/out/win-x64/…` |
| `third-party-licenses/Windows-ARM64/…` | `Support/licenses/out/win-arm64/…` |

Every distribution bundle already carries the same materials internally
(`THIRD_PARTY_NOTICES.md`, `LICENSES/`, `sbom.spdx.json`, `sbom.cdx.json`, `SHA256SUMS.txt`),
so recipients of the DMG/ZIPs get the full texts even without the repository.

## Obligations covered

- **LGPL-2.1-or-later (libmtp 1.1.23 modified, libusb 1.0.30):** complete corresponding source
  offer + relink kit inside the macOS bundle (`Contents/Resources/TransferSources/`: object files,
  static libraries, build/link scripts, tarballs of the exact upstream sources) so a recipient can
  relink the helper with modified versions; notices state the modification and the license.
- **BSD / 0BSD / Zlib / MIT / Apache-2.0 components:** copyright + license texts byte-for-byte in
  `LICENSES/` (libarchive, xz, zlib, PDFium + vendored/DEPS per-component texts, Swift runtime,
  ICU, Avalonia, SkiaSharp/HarfBuzzSharp, MicroCom, Tmds.DBus, ANGLE, Hugeicons).
- **.NET 10 runtime:** MIT binaries plus the .NET Library License text; `THIRD-PARTY-NOTICES`
  runtime file included in the Windows portable folders.
- **VC++ app-local redistributables:** VS 2022 Distributable Code terms + REDIST list; the
  notices flag the restrictive redist EULA texts for legal review (internal note carried from
  stage 12.4B; public notices include the Microsoft terms texts).
- **Fonts (OFL-1.1):** Geologica, Onest, Sawarabi Gothic license texts bundled with the fonts.
- **orlp/ed25519 (zlib):** vendored C implementation used for update-feed signature verification.

## Application code

KM Studio's own source code is **not published** (closed-source decision of the owner). The public
repository hosts releases, documentation, issue tracking and third-party license materials only.