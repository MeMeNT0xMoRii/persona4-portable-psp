# Troubleshooting

Read [known issues](known-issues.md) and the [Alpha 3 release notes](releases/v0.1.0-alpha.3.md) before reporting.

| Symptom | First action |
| --- | --- |
| ISO rejected | Confirm original compatible USA PS2 edition, readable uncompressed ISO and the documented input requirements. Do not substitute unknown images. |
| Dependency download or checksum fails | Retry the same pinned dependency when the connection is available; use a documented verified offline option only if supported. Do not replace tools with random versions or bypass verification. |
| Compile or path error | Choose a dedicated writable cache with Ctrl+K before starting. If the compiler cache path is rejected, select a short ASCII path (maximum 64 characters) when prompted. Ensure free space on cache and output drives. Preserve the actual error code. Do not disable antivirus, change system security or mix old builder files. |
| Interrupted or incomplete preparation | Keep verified work/cache if supported; retry using the same inputs or choose a fresh output. Never install a partial output. |
| Movie verification fails (e.g. P4CT017) | If the ZIP and input requirements match, keep the exact version, movie ID and redacted error excerpt; report the issue. P4CT017 was observed on an affected Alpha 2 HF2 host and is not confirmed fixed by Alpha 3. Do not bypass verification or repeatedly restart a failing Full build. |
| Update unavailable | Alpha 3 is Full-only. Use a fresh output folder, preserving the existing installation and external save backups. |
| Game fails to start | Confirm the complete generated P4P folder, homebrew-capable device, compatible model and release identity. Do not mix EBOOT/data/packs or use a legacy prebuilt executable. |
| Crash, freeze or progression issue | Preserve the last action, build, location/floor, and relevant error text. Keep original logs/dump locally before relaunching if present. Do not repeatedly provoke a crash or risk your only save. |
| Save/load concern | Stop further writes; preserve the original save backup. Do not attempt undocumented conversion or overwrite. |

Use [the reporting guide](reporting.md). Raw diagnostics can include private information and game-derived data; share only a reviewed, necessary excerpt. If no approved private reporting channel exists, do not post sensitive material.
