# Changelog

## Unreleased — Alpha 2 development

The b671 / Builder-017 private acceptance candidate includes Manual Skill Inheritance for all five standard fusion methods, Golden-inspired dialogue fast-forward, targeted renderer and interface corrections, performance and save/exit safety work, a redesigned Windows interface, restored navigator presentation and optional ISO-generated animated XMB media. Personal Full installation and PSP acceptance are pending. See the [Alpha 2 development preview](docs/alpha2-development-preview.md) for implemented changes, work in progress and test limitations. This is not a released version or a final changelog.

## v0.1.0-alpha.1 — first public alpha (2026-12-08)

- **Runtime b651** restores the 6F label and improves dungeon footstep timing. It retains b650 Castle transition fixes.
- **Presentation** includes widescreen UI adaptations, a clipped minimap, PSP-specific save/load prompts and local XMB customization.
- **Windows builder 0.1.0-preview.9** provides Full and Update workflows, a responsive dark interface, a proportional XMB preview and editable local feedback. FFmpeg/ffprobe and vgmstream come from separate, pinned provider downloads. The published builder uses a TV-themed Windows interface and separate preview-only XMB graphics; actual PSP default artwork is preserved. Local XMB customization is supported.
- **Full installation** retries unstable H.264 output with a deterministic, hash-verified profile. Existing approved movie bytes remain valid for Update. The b651 gameplay runtime is unchanged.
- **Build progress** distinguishes completed phases, measured current work and verified cache reuse. An ISO-check estimate appears when throughput is stable enough.

[Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) record the tested scope and limits. [GitHub release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1) is the authoritative location for downloadable assets.
