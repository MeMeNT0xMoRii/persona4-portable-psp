# Installation — Persona4 PORTABLE Alpha 1

**v0.1.0-alpha.1 (b651).** This guide describes the tested Preview.9 Windows x64 preparation workflow. See the [release notes](releases/v0.1.0-alpha.1.md) for verification scope and download availability.

## What you need

- A legally obtained, compatible original Persona 4 PlayStation 2 USA disc image (ISO, SLUS-21782). Other regions, modified images and UNDUB editions are not confirmed for this release. The utility checks compatibility.
- A Windows x64 PC, local disk space for the ISO, compiler/cache, intermediate resources and output, and internet access for the initial required dependency downloads unless a verified offline workflow is supplied. Exact supported Windows versions beyond the tested host and minimum disk requirements have not been established; see [compatibility](compatibility.md).
- A homebrew-capable PSP with 64 MB RAM (Go/2000/3000 target models; actual tested devices listed in [compatibility](compatibility.md)). PSP-1000 support is not established.
- Enough free storage on the PSP. Keep a private backup of your existing installation and saves.

## Full installation

1. Download the [Windows builder ZIP](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/Persona4-PORTABLE-v0.1.0-alpha.1-Builder.zip) and [SHA256SUMS.txt](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt) from the [Alpha 1 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1). The automatically generated Source code archives are not substitutes for the builder.
2. Check the ZIP's SHA-256 with PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath 'Persona4-PORTABLE-v0.1.0-alpha.1-Builder.zip'`. Compare the complete digest with the published checksum from the release. A checksum confirms identity, not that unknown software is trustworthy. Do not bypass security warnings.
3. Extract the complete ZIP to a local Windows folder. Keep the executable, companion directories, helpers and source inputs together as supplied. Do not run only an EXE extracted in isolation.
4. Open **Persona4 PORTABLE Builder.exe**. Choose **Full installation**, select the compatible ISO and a new local PC output folder. Do not build directly onto the PSP.
5. Check the requirements, choose optional XMB appearance, select **Build & prepare** and wait for completion. Do not interrupt file copying or disconnect storage while writing.
6. Connect the PSP in USB mode (or use its supported storage access). Copy the **entire** generated `P4P` directory into `PSP/GAME/`, so the executable is at `PSP/GAME/P4P/EBOOT.PBP`. For an established categories plugin, a compatible subfolder layout may be used only if confirmed; do not assume all plugins/paths work.
7. Safely disconnect storage. From Game on the XMB, launch **Persona4 PORTABLE**. Check boot, load/new game, normal movement and menu navigation.

Keep the local build/cache, `prepare.log` and `P4P/installation.json` on the PC if you need to resume or troubleshoot. Do not publish the locally generated game folder. For future updates see [Windows builder](windows-builder.md); for errors see [troubleshooting](troubleshooting.md).

## Existing installations and saves

Use a separate fresh folder or keep an independent backup before installing a new build. Do not overwrite or delete your original saves, do not mix unknown runtime/resource versions, and do not assume that a save from another edition or emulator is interchangeable. Exact save compatibility and any migration path are not established for Alpha 1. Never attach saves or save hashes to reports.

## PPSSPP

Use an isolated emulator profile and the complete generated installation, not an EBOOT alone. Select the local EBOOT from the generated P4P folder (or place the complete folder in the emulator's configured memory-stick GAME directory). See the actual tested version and scope in [compatibility](compatibility.md). Emulator results do not guarantee real PSP behavior.
