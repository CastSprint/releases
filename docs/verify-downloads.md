# Verify a CastSprint download with SHA-256

Open the [GitHub release](https://github.com/CastSprint/releases/releases) for your product. If its assets include `SHA256SUMS` or a `.sha256` file, download the manifest from the same tag as your installer and locate the hash for the exact filename.

## macOS and Linux

Run this command from the folder containing the installer. Replace the example filename with the actual asset name.

```sh
shasum -a 256 "CastSprint-Screen-v0.3.3-macOS.dmg"
```

## Windows PowerShell

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\CastSprint-Audio-v0.1.1-Windows-x64.exe"
```

Compare the full 64-character digest with the published value. If the hashes differ, download the matching asset again before installing. A checksum verifies file integrity against the published digest. Follow the platform's installer or code-signing prompts separately.

For installation and platform requirements, use the [CastSprint download center](https://castsprint.com/download) and [compatibility guide](https://castsprint.com/compatibility).
