# Premium Launcher Downloads

Official public distribution channel for **Premium Launcher**.

This repository contains release artifacts only. The application source is proprietary and kept in a private repository.

## Release assets

| File | Purpose |
|---|---|
| `PremiumLauncher-Setup.exe` | Full Windows installer |
| `PremiumLauncher-Update.zip` | In-app update package |
| `update-manifest.json` | Version metadata and SHA-256 integrity |
| `PremiumLauncher-Setup.SHA256.txt` | Installer checksum |
| `release-trust-report.json` | Automated release trust audit |

## Trust

- Release artifacts are scanned with Microsoft Defender before publication.
- The launcher verifies update packages against the published SHA-256 manifest.
- Current builds may be unsigned; Windows SmartScreen reputation is separate from malware scanning.
- Download only from releases published in this repository.

## Privacy and support

Premium Launcher stores player profiles and account data locally. Never share logs containing account or server information in public issues.
