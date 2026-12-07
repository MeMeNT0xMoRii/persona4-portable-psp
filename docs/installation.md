# Installation — Persona4 PORTABLE Alpha 1

**Preparation edition: v0.1.0-alpha.1.** The public package is not available yet. This guide describes the intended installation workflow; exact supported requirements and final build identification will be confirmed in the [release notes](releases/v0.1.0-alpha.1.md).

## What you need

- A legally obtained, compatible original Persona 4 PlayStation 2 USA disc image (ISO, SLUS-21782). Other regions, modified images and UNDUB editions are not confirmed for this release. The utility checks compatibility.
- A Windows x64 PC, local disk space for the ISO, compiler/cache, intermediate resources and output, and internet access for the initial required dependency downloads unless a verified offline workflow is supplied. Exact supported OS and space requirements: see final release notes.
- A homebrew-capable PSP with 64 MB RAM (Go/2000/3000 target models; actual tested devices listed in [compatibility](compatibility.md)). PSP-1000 support is not established.
- Enough free storage on the PSP. Keep a private backup of your existing installation and saves.

## Full installation

1. Obtain the approved Windows builder ZIP and its checksum from the [release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases) once published. There is no approved download yet.
2. Check the ZIP's SHA-256 with PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath 'path-to-downloaded-builder.zip'`. Compare the complete digest with the published checksum from the release. A checksum confirms identity, not that unknown software is trustworthy. Do not bypass security warnings.
3. Extract the complete ZIP to a local Windows folder. Keep the executable, companion directories, helpers and source inputs together as supplied. Do not run only an EXE extracted in isolation.
4. Open the builder executable named in the release notes. Choose **Full installation**, select the compatible ISO and a new local PC output folder. Do not build directly onto the PSP.
5. Check the requirements, choose optional XMB appearance if available, start preparation and wait for the full installation to be marked complete. Do not interrupt file copying or disconnect storage while writing.
6. Connect the PSP in USB mode (or use its supported storage access). Copy the **entire** generated `P4P` directory into `PSP/GAME/`, so the executable is at `PSP/GAME/P4P/EBOOT.PBP`. For an established categories plugin, a compatible subfolder layout may be used only if confirmed; do not assume all plugins/paths work.
7. Safely disconnect storage. From Game on the XMB, launch **Persona4 PORTABLE**. Check boot, load/new game, normal movement and menu navigation.

Keep the local build/cache and manifest on the PC if you need to resume or troubleshoot. Do not publish the locally generated game folder. For future updates see [Windows builder](windows-builder.md); for errors see [troubleshooting](troubleshooting.md).

## Existing installations and saves

Use a separate fresh folder or keep an independent backup before installing a new build. Do not overwrite or delete your original saves, do not mix unknown runtime/resource versions, and do not assume that a save from another edition or emulator is interchangeable. Exact save compatibility and any migration path are not established for Alpha 1. Never attach saves or save hashes to reports.

## PPSSPP

Use an isolated emulator profile and the complete generated installation, not an EBOOT alone. Select the local EBOOT from the generated P4P folder (or place the complete folder in the emulator's configured memory-stick GAME directory). Use the actual tested version/settings listed in compatibility after validation. Emulator results do not guarantee real PSP behavior.
