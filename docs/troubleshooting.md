# Troubleshooting

Read [known issues](known-issues.md) and the [Alpha 2 release notes](releases/v0.1.0-alpha.2.md) before reporting.

| Symptom | First action |
| --- | --- |
| ISO rejected | Confirm original compatible USA PS2 edition, readable uncompressed ISO and the documented input requirements. Do not substitute unknown images. |
| Dependency download or checksum fails | Retry the same pinned dependency when the connection is available; use a documented verified offline option only if supported. Do not replace tools with random versions or bypass verification. |
| Compile or path error | Use a short local Windows folder, with enough space and normal write access. Preserve the actual error code. Do not disable antivirus, change system security or mix old builder files. |
| Interrupted or incomplete preparation | Keep verified work/cache if supported; retry using the same inputs or choose a fresh output. Never install a partial output. |
| Alpha 2 movie verification fails (e.g. P4CT012) | Download Builder HF2 from the [Alpha 2 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.2), verify the ZIP, extract into a separate folder and use Full with a fresh output directory. Preserve your old installation and saves. If the error persists, share a reviewed error excerpt and builder version; do not bypass verification or repeatedly restart a failing Full build. |
| Update rejected | Keep the original folder/saves; use HF2 or later compatible builder for installations created with HF2's portable P4CT012 output. Use Full installation in a separate folder if compatibility cannot be established. |
| Game fails to start | Confirm the complete generated P4P folder, homebrew-capable device, compatible model and release identity. Do not mix EBOOT/data/packs or use a legacy prebuilt executable. |
| Crash, freeze or progression issue | Preserve the last action, build, location/floor, and relevant error text. Keep original logs/dump locally before relaunching if present. Do not repeatedly provoke a crash or risk your only save. |
| Save/load concern | Stop further writes; preserve the original save backup. Do not attempt undocumented conversion or overwrite. |

Use [the reporting guide](reporting.md). Raw diagnostics can include private information and game-derived data; share only a reviewed, necessary excerpt. If no approved private reporting channel exists, do not post sensitive material.
