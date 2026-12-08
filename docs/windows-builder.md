# Windows builder

Alpha 1 uses the tested **0.1.0-preview.9** preparation path for Windows x64. Start **Persona4 PORTABLE Builder.exe** from the fully extracted package. It builds runtime **b651** and prepares resources locally from your own compatible Persona 4 PS2 USA ISO (SLUS-21782). See the [release notes](releases/v0.1.0-alpha.1.md) and [release assets](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1) for the actual downloadable package. The published Alpha 1 package uses the TV-themed Windows interface. Verify its identity using the matching release checksum.

## Build and update

| Mode | Inputs and output |
| --- | --- |
| **Full installation** | Choose the ISO and a separate output folder. The completed installation is written to `P4P`. |
| **Update existing installation** | Choose the same supported ISO, a compatible existing `P4P` folder and a separate output folder. The builder checks source files and writes `P4P-update`. |

For a fresh build choose **Build & prepare**. The first run may download the pinned PSPDEV compiler, upstream source archive, FFmpeg/ffprobe 9.0.1 and vgmstream r2168. An interrupted Full installation can resume using the same builder, ISO and output folder. Use a separate output folder when switching from an older builder version. The progress bar shows completed phases. The current phase reports measured work and verified reuse where available. During ISO hashing, a stable throughput can yield an estimate for that phase.

If a standard H.264 encode does not match the b651 reference, the builder generates that movie with a separately verified deterministic profile. It validates both the image stream and the original movie audio.

Back up the installed game and saves before updating. Copy all entries listed under `copy_into_p4p` in `P4P-update/update.json` together into a copy of the compatible installation. The set includes matched EBOOT, data, strings and a replacement receipt. The builder adds required replacement packs if necessary. Keep compatible archives, SOUND and VIDEO. If Full installation is requested, use a fresh output directory and keep the original save backup.

## XMB appearance

The title is **Persona4 PORTABLE** and the installation folder is **P4P**. Use **Game Icon (ICON0)** to choose an image for a 144 × 80 slot or **Background (PIC1)** for 480 × 272. The builder fits custom images to those slots. **Show Game Description (PIC0)** controls the 310 × 180 overlay. Reset buttons restore the shipped images, and **Reset appearance** turns PIC0 back on. The built-in preview illustrates the XMB layout: its default ICON0 uses a TV pictogram and its default PIC0 omits the logo. These preview-only graphics are not a pixel-exact representation of the default PSP output. The actual generated PSP default artwork uses the original-design assets; custom image selection applies to the actual output. Custom artwork may change the EBOOT checksum while leaving its native payload unchanged. Use artwork you are entitled to use.

## Feedback

**Report a Bug** and **Give Feedback** open editable local reports. Review and copy the report before sharing. The tool writes build diagnostics to `prepare.log` in the output folder. Redact identifying paths before sharing excerpts. See the [reporting guide](reporting.md).
