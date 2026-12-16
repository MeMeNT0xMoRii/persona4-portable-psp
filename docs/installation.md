# Installation — Persona4 PORTABLE Alpha 2

**v0.1.0-alpha.2 (b671).** This guide describes the Alpha 2 Windows x64 preparation workflow. See the [release notes](releases/v0.1.0-alpha.2.md) for verification scope and download availability.

**Builder Hotfix 2 — December 16, 2026.** The current Windows package is `0.1.0-alpha.2+builder.19.hf2`. HF1 did not resolve the reported P4CT012 movie verification failure on the affected PC. HF2 adds a separately verified portable fallback for that movie; unverified outputs remain rejected. The PSP runtime remains b671, with no gameplay changes. A clean Full installation and separate fallback tests succeeded on the development host; confirmation on the affected PC is still pending. Working Alpha 2 installations do not need rebuilding.

## What you need

- A legally obtained, compatible original Persona 4 PlayStation 2 USA disc image (ISO, SLUS-21782). Other regions, modified images and UNDUB editions are not confirmed for this release. The utility checks compatibility.
- A Windows x64 PC, local disk space for the ISO, compiler/cache, intermediate resources and output, and internet access for the initial required dependency downloads unless a verified offline workflow is supplied. Plan around 45 GB free on the PC for a fresh build and caches (planning allowance, not a measured minimum). Exact Windows version coverage is not established; see [compatibility](compatibility.md).
- A homebrew-capable PSP with 64 MB RAM (Go/2000/3000 target models; actual tested devices listed in [compatibility](compatibility.md)). PSP-1000 support is not established.
- Enough free storage on the PSP. Keep a private backup of your existing installation and saves.

## Full installation

1. Download the [Alpha 2 Windows builder HF2 ZIP](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/Persona4-PORTABLE-v0.1.0-alpha.2-Builder019-HF2.zip) and [SHA256SUMS.txt](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/SHA256SUMS.txt) from the [Alpha 2 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.2). The automatically generated Source code archives are not substitutes for the builder. For [Alpha 1](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1), use its own [installation guide](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/a4e64f4eff0d0d94867972ba1b43f6949b18ff20/docs/installation.md) and matching checksum.
2. Check the ZIP's SHA-256 with PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath 'Persona4-PORTABLE-v0.1.0-alpha.2-Builder019-HF2.zip'`. Compare the complete digest with the published checksum from the release. A checksum confirms identity, not that unknown software is trustworthy. Do not bypass security warnings.
3. Extract the complete ZIP to a local Windows folder. Keep the executable, companion directories, helpers and source inputs together as supplied. Do not run only an EXE extracted in isolation.
4. Open **Persona4 PORTABLE Builder.exe**. Choose **Full installation**, select the compatible ISO and a new local PC output folder. Do not build directly onto the PSP.
5. Check the requirements, choose optional XMB appearance (description and animation/audio), select **Build & prepare** and wait for completion. Do not interrupt file copying or disconnect storage while writing.
6. Connect the PSP in USB mode (or use its supported storage access). Copy the **entire** generated `P4P` directory into `PSP/GAME/`, so the executable is at `PSP/GAME/P4P/EBOOT.PBP`. For an established categories plugin, a compatible subfolder layout may be used only if confirmed; do not assume all plugins/paths work.
7. Safely disconnect storage. From Game on the XMB, launch **Persona4 PORTABLE**. Check boot, load/new game, normal movement and menu navigation.

Keep the local build/cache, `prepare.log` and `P4P/installation.json` on the PC if you need to resume or troubleshoot. Do not publish the locally generated game folder. For future updates see [Windows builder](windows-builder.md); for errors see [troubleshooting](troubleshooting.md).

## Existing installations and saves

Use a separate fresh folder or keep an independent backup before installing a new build. Do not overwrite or delete your original saves, do not mix unknown runtime/resource versions, and do not assume that a save from another edition or emulator is interchangeable. Compatible Alpha 1 updates were checked on isolated copies, including existing save/backup/configuration files. Back up saves externally; this is not a general save compatibility or storage safety guarantee. Never attach saves or save hashes to reports.

## PPSSPP

Use an isolated emulator profile and the complete generated installation, not an EBOOT alone. Select the local EBOOT from the generated P4P folder (or place the complete folder in the emulator's configured memory-stick GAME directory). See the actual tested version and scope in [compatibility](compatibility.md). Emulator results do not guarantee real PSP behavior.

## Updating from Alpha 1

Use **Update existing installation** with the same supported ISO and a compatible Alpha 1 `P4P` folder. Choose a separate PC output directory. Apply every entry in `copy_into_p4p` from `P4P-update/update.json` together to a backup copy. Do not mix individual EBOOT/data files or delete saves. If the builder requires Full installation, follow the Full workflow. If an installation uses the new portable P4CT012 output, use HF2 or a later compatible builder for updates; older builders may reject it.
