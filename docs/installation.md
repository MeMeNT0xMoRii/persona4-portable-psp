# Installation — Persona4 PORTABLE Alpha 3

**Runtime b844 · Windows x64 Builder-002 Notices01 · Full only.** [Release notes](releases/v0.1.0-alpha.3.md).

## Requirements

- Compatible, legally obtained original Persona 4 PS2 USA ISO (SLUS-21782). Other editions are not established.
- Windows x64, internet access for first-time dependency downloads, and substantial free space for ISO, temporary build files, cache and output (around 45 GB planning allowance from the earlier workflow, not a measured Alpha 3 minimum).
- Homebrew-capable PSP Go, PSP-2000 or PSP-3000 target device with healthy storage. The tested default output occupies about 5.95 GB (5.54 GiB); allow at least 6 GB plus headroom. PSP-1000 unsupported.
- External backups of your saves and any earlier installation.

## Full installation

1. Download [the ZIP](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip) and [SHA-256 file](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip.sha256) from [the Alpha 3 release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.3). GitHub's automatic source archives are not the builder.
2. Verify with PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath 'Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip'`. Compare the complete digest, extract the complete ZIP into a fresh local Windows folder (the inner directory is still named Builder002) and keep all companion files together.
3. Open **Persona4 PORTABLE Builder.exe**, choose **Full installation**, select a compatible legally obtained original Persona 4 PS2 USA ISO (SLUS-21782), and a fresh local output folder. Keep the default XMB settings for the tested path.
4. Choose **Build & prepare**. Wait for all 7 phases and Ready. Never transfer an incomplete output; do not bypass verification. Internet access is needed for first-time pinned dependency downloads.
5. Back up your saves externally and your existing installation. Copy the complete generated `P4P` folder into `PSP/GAME/` on healthy storage in a supported 64 MB RAM PSP, then safely disconnect and launch from the XMB. Use backed-up copies for testing.
 
## Cache and first-time preparation

The default cache is `%LOCALAPPDATA%\P4P\Cache`. Press **Ctrl+K** before starting to choose another dedicated, writable cache folder. Keep it separate from the ISO, program and output. If the compiler cache path is too long or contains non-ASCII characters, the builder can prompt for a short ASCII cache folder (maximum 64 characters). Advanced overrides: `--build-cache` and `--native-cache`. Ensure adequate free space on both cache and output drives.

## Existing installations and saves

Update from Alpha 1 or Alpha 2 is not supported by this package. Build to a new folder, back up your installation and saves, never apply individual runtime or data files to older versions, and do not assume universal save compatibility. Keep original backups outside PSP storage. Stop on save or storage anomalies.

## PPSSPP

Use an isolated emulator profile and the complete generated P4P folder. The packaged b844 was smoke-tested in PPSSPP 1.20.4.

[Known issues](known-issues.md) · [Windows builder](windows-builder.md) · [Troubleshooting](troubleshooting.md) · [Historical Alpha 2 installation](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/3a85a34da0792366868ecb0f75a1daa88d8050cf/docs/installation.md).
