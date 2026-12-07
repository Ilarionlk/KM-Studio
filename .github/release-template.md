# Release notes template

Use the title `KM Studio <version>` and tag `v<version>`. The first public release is `KM Studio 1.0.0` with tag `v1.0.0`.

## Changes

Summarize new features, improvements, and fixes in this version. Include known limitations that affect installation or use.

## Downloads

Upload the final macOS Universal, Windows x64, and Windows ARM64 packages as release assets. Add a direct link for each package to the release notes and update the matching links in the README once they are live. Include supported OS versions, installation steps, and any version-specific update instructions.

## SHA-256 checksums

Attach a `SHA256SUMS.txt` file with the SHA-256 digest and exact filename for each package.

## Update feed

The permanent public URL for the signed update feed is:

`https://raw.githubusercontent.com/Ilarionlk/KM-Studio/main/releases.json`

Publish the production Ed25519-signed `releases.json` at the root of `main` after the approved release assets are publicly available. Use the format expected by KM Studio. Verify the feed signature and check that the app selects the correct package on macOS and both Windows architectures.

Keep the feed URL consistent across releases. Publish production release assets and the signed feed only after final acceptance and approval from the project owner.
