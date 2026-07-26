# BanditKin Self-Host Releases

Official, signed download releases for **BanditKin Self-Host**.

BanditKin Self-Host lets a circle run its own private relay on hardware it
controls. Circle content remains end-to-end encrypted by the BanditKin app;
the relay stores and forwards encrypted records and does not hold a circle's
encryption key.

## What is here

Each release contains the self-host installer packages, the corresponding
AGPL-3.0-only source, installation guide, checksums, SBOMs, vulnerability
reports, and Sigstore verification bundles.

For most installations, download the **Online** package. It installs the
signed multi-architecture container image on a host with Internet access.
Choose an **Offline** package only when the host cannot pull that image during
installation:

| Package | Intended host |
| --- | --- |
| `BanditKin-SelfHost-Online-<build>.zip` | Recommended; any supported Internet-connected host |
| `BanditKin-SelfHost-Offline-amd64-<build>.zip` | Intel or AMD 64-bit host |
| `BanditKin-SelfHost-Offline-arm64-<build>.zip` | Apple Silicon, ARM64 NAS, or 64-bit Raspberry Pi |
| `BanditKin-SelfHost-Source-<build>.zip` | Corresponding AGPL-3.0-only source; not needed for a normal installation |

Installation requires Docker: Docker Desktop on Windows and macOS, Docker
Engine on Linux, or the built-in container manager on Synology, QNAP, and
Unraid. The BanditKin app also requires an HTTPS address for your relay. The
guide covers both.

Read the versioned `BanditKin-SelfHost-Guide-<build>.pdf`, `.html`, or `.md`
before installing. The guide covers Windows, macOS, Linux, common NAS systems,
backups, HTTPS, updates, and pairing the app with a self-hosted relay.

## Verify before installing

1. Download the package and its matching files from the same release.
2. Verify its SHA-256 digest using `SHA256SUMS.txt`.
3. Verify the included Sigstore bundle before trusting a download.
4. Keep the package's `release-manifest.json`, checksum file, and signature
   bundles with your installation records.

The installation guide contains the complete verification and update
instructions. Do not share your generated configuration, invite QR codes,
operator credentials, or private backups.

## Privacy and updates

Self-hosted circle traffic uses your relay rather than BanditKin Cloud storage.
The phone app continues to encrypt circle content end to end. The included
updater can obtain publisher-signed public map, routing, road, U-turn, and
reviewed ALPR data for the regions you select; it checks signatures and hashes
and retains the last known good data if an update is incomplete or invalid.

Self-hosting is free forever. You provide the host hardware, storage,
electricity, Internet connection, and any VPN, domain, or HTTPS service you
choose to use.

## License and brand

The self-host server, installers, updater, and included self-host interface
are licensed under **AGPL-3.0-only**. See `LICENSING.md`,
`LICENSE-AGPL-3.0.txt`, and the corresponding source archive in each release.

BanditKin trademarks are not included in that license. Modified redistributions
must use distinct branding unless separately authorized. See `TRADEMARKS.md`.

This repository is releases-only. It does not contain the BanditKin Android
application, managed service, production infrastructure, customer data, or
private keys.

Support and setup documentation: [banditkin.com/self-host](https://banditkin.com/self-host)
