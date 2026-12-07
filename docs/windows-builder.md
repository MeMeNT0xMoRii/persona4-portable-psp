# Windows builder

The source-build preparation utility compiles the PSP runtime and converts the resources locally from your own compatible Persona 4 PS2 USA ISO. No prebuilt game executable or extracted game data is provided in the public package. The final package name, executable, version, requirements and supported options will be recorded in [Alpha 1 release notes](releases/v0.1.0-alpha.1.md).

## Standard modes

| Mode | Purpose |
| --- | --- |
| **Full installation** | Prepare a complete P4P folder, including executable, matching runtime data, resources, audio and movies. Required for first installation or unknown/incompatible prior installation. |
| **Update existing installation** | Planned compatible-update mode: select the existing installation/manifest if requested, use the matching ISO when needed, and produce a separate update output with matching launch files and any required changed resources. Availability and exact behavior subject to final package validation. |

The intended normal interface automatically determines which resource packs need rebuilding. Users should not have to choose internal pack formats. Advanced/developer options are not required for ordinary installs.

## Full installation workflow

Select the ISO and a local destination, follow the builder's checks, then start. Initial downloads and compilation may take time depending on the PC, network and cache. No exact duration is guaranteed. Use the same verified inputs when retrying, keep the output/cache local, and follow the actual error instructions. A failed or partial build is not ready to install.

## Updating

1. Back up the entire existing P4P folder and personal saves separately.
2. Select **Update existing installation** only if the release supports your existing installation. Follow the actual compatibility checks; if the tool requires Full installation, use it.
3. Generate to a separate PC directory. Check the update manifest and the documented compatible source build.
4. Apply **all** supplied update files together to a copy of the compatible installation; do not pick only EBOOT.PBP or manually omit data or packs. Normally the matching set includes EBOOT.PBP, p4data.bin and p4str.bin, plus changed/required resources as indicated. Preserve compatible unchanged archives, SOUND, VIDEO and saves.
5. Verify the resulting installation and launch it. If anything is unclear, stop and use a new Full installation instead. Keep the old working installation and original saves intact.

No unattended overwrite of a PSP installation, automatic report upload or automatic replacement of dependencies is assumed. The actual release package governs supported inputs, modes and error behavior.

## XMB appearance

The product title is **Persona4 PORTABLE** and installation folder **P4P**. The intended options are project-default or user-supplied PNG icon (ICON0, 144 × 80) and background (PIC1, 480 × 272), reset to default, plus a project information overlay (PIC0, 310 × 180) on/off. Use the preview and preserve image proportions; actual options and validation are confirmed per release. Use only artwork you are entitled to use. Custom art can change the PBP checksum without changing the embedded runtime; do not use appearance alone to identify a build.

## Feedback

The intended Report a Bug / Give Feedback actions allow a local, editable report and an explicit copy or browser action. Review it before sharing; do not attach raw logs, personal paths, game data or saves. The [reporting guide](reporting.md) is available separately. No telemetry or automatic upload is intended; actual behavior must be confirmed from the final package.
