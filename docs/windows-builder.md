# Windows builder

Alpha 2 (v0.1.0-alpha.2) targets **b671** on Windows x64. Start **Persona4 PORTABLE Builder.exe** from the fully extracted package with your compatible original Persona 4 PS2 USA ISO (SLUS-21782) and internet access. See the [release notes](releases/v0.1.0-alpha.2.md) and [GitHub Releases](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases). Check the version and verify the [Alpha 2 checksum](releases/v0.1.0-alpha.2-SHA256SUMS.txt). The [Alpha 2 HF1 ZIP](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/Persona4-PORTABLE-v0.1.0-alpha.2-Builder018-HF1.zip) is available. For Alpha 1, use the [Alpha 1 builder guide](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/a4e64f4eff0d0d94867972ba1b43f6949b18ff20/docs/windows-builder.md) with its matching package.

**Builder Hotfix 1 — December 16, 2026.** The current Windows package is `0.1.0-alpha.2+builder.18.hf1`. It addresses a movie-encoding verification failure that could stop preparation on some Windows systems (including the reported P4CT012 error). The PSP runtime remains b671; there are no gameplay changes or relaxed media validation. Existing working Alpha 2 installations do not need to be rebuilt. A clean Full installation completed all preparation phases in internal testing; confirmation on the originally affected PC is still pending.

The redesigned black-and-yellow interface uses a compact two-column layout while preserving the XMB preview and customization controls. The maintainer has approved Alpha 2 for release; detailed PSP model, firmware and individual hardware-test coverage have not been separately reported.

## Build and update

| Mode | Inputs and output |
| --- | --- |
| **Full installation** | Choose the ISO and a separate output folder. The completed installation is written to `P4P`. |
| **Update existing installation** | Choose the same supported ISO, a compatible existing `P4P` folder and a separate output folder. The builder checks source files and writes `P4P-update`. |

For a fresh build choose **Build & prepare**. The first run may download the pinned PSPDEV compiler, upstream source archive, FFmpeg/ffprobe, vgmstream and atracdenc when needed. An interrupted Full installation can resume using the same builder, ISO and output folder. Use a separate output folder when switching from an older builder version. The progress bar shows completed phases. The current phase reports measured work and verified reuse where available. During ISO hashing, a stable throughput can yield an estimate for that phase.

If a standard H.264 encode does not match the pinned movie reference, the builder generates that movie with a separately verified deterministic profile. It validates both the image stream and the original movie audio.

Back up the installed game and saves before updating. Copy all entries listed under `copy_into_p4p` in `P4P-update/update.json` together into a copy of the compatible installation. The set includes matched EBOOT, data, strings and a replacement receipt. The builder adds required replacement packs if necessary. Keep compatible archives, SOUND and VIDEO. If Full installation is requested, use a fresh output directory and keep the original save backup.

## XMB appearance

The title is **Persona4 PORTABLE** and the installation folder is **P4P**. Use **Game Icon (ICON0)** to choose an image for a 144 × 80 slot or **Background (PIC1)** for 480 × 272. The builder fits custom images to those slots. **Show Game Description (PIC0)** controls the 310 × 180 overlay. Reset buttons restore the shipped images; appearance controls allow the description and animated media to be selected independently. The built-in preview illustrates the XMB layout: its default ICON0 uses a TV pictogram and its default PIC0 omits the logo. These preview-only graphics are not a pixel-exact representation of the default PSP output. The actual generated PSP default artwork uses the original-design assets; custom image selection applies to the actual output. Custom artwork may change the EBOOT checksum while leaving its native payload unchanged. Use artwork you are entitled to use.

### Animated XMB icon and audio

The optional animated icon and matching audio are generated locally from the supported ISO, not supplied as extracted game media. The development package produces a 144 × 80 video (299 frames, about 10 seconds) and a matching audio loop. The pair occupies 472,976 bytes in the tested default EBOOT. The animation option is independent of PIC0. Opting out removes builder-generated animation/audio; compatible custom slot data is preserved under the tested update behavior. Verify playback and sound on your own PSP. The Windows preview is static and illustrative, not a live preview of the actual PSP animation.

## Feedback

**Report a Bug** and **Give Feedback** open editable local reports. Review and copy the report before sharing. The tool writes build diagnostics to `prepare.log` in the output folder. Redact identifying paths before sharing excerpts. See the [reporting guide](reporting.md).
