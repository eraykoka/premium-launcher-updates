# Premium Launcher Updates

Public auto-update + Setup channel for **Premium Launcher**.

## Latest

- Release: https://github.com/eraykoka/premium-launcher-updates/releases/latest
- Prefer **`PremiumLauncher-Setup.exe`** for friends
- In-app updates use `update-manifest.json` + SHA-256

## Trust / browser “Virüs algılandı”

Builds are currently **unsigned** (no Authenticode certificate). Edge/Chrome “virus detected” or SmartScreen warnings are usually **low file reputation**, not a Microsoft Defender malware detection on the published EXEs.

Each release includes:

- `release-trust-report.json` — local Defender scan results (`clean`) + SHA-256
- `PremiumLauncher-Setup.SHA256.txt` — Setup integrity

If Windows shows SmartScreen: **More info → Run anyway**.  
Microsoft false-positive form: https://www.microsoft.com/en-us/wdsi/filesubmission

Removing the warning for everyone requires a trusted code-signing certificate (see project DEC-020). Auto-update integrity does **not** require that certificate — SHA-256 already protects the channel.

## Assets (every Latest release)

| File | Purpose |
|------|---------|
| `PremiumLauncher-Setup.exe` | Versionless installer |
| `PremiumLauncher-Setup.SHA256.txt` | Setup hash |
| `PremiumLauncher-Update.zip` | Auto-update payload |
| `update-manifest.json` | Version / URL / sha256 |
| `release-trust-report.json` | Defender + Authenticode evidence |