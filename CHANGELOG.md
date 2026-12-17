# Changelog

## v0.1.0-alpha.3 — b844 / Builder-002 Notices01 (2026-12-17)

- **Portable Extras:** access optional QoL settings from the in-game Config menu, including Faster Walking on supported town routes, difficulty selection in supported gameplay states, and a read-only monthly calendar.
- **School Hints:** optional markers for verified classroom and exam answers.
- **Social Link Hints:** optional music-note rankings for supported dialogue choices, with locked-choice indicators and heart markers for selected verified relationship choices.
- **Cooking Hints:** optional bowl markers for supported recipes.
- **Affinity Assist:** optional weakness indicators for appropriate skills and targets, based only on previously discovered enemy weaknesses.
- **Social Stat progress:** progress bars and remaining points to the next rank (or MAX) in the protagonist's status screen.
- **Presentation and runtime:** further widescreen UI, card/fusion and battle presentation refinements, selected field/battle transition fixes, and targeted memory/cache and rendering improvements. Performance and stability are still in development.
- Windows x64 Builder-002 Full-only build; user-local default cache, explicit cache selection, unchanged b844 payload and accepted appearance. Update is disabled; final cold-host/media compatibility remains open.
- Notices01: documentation-only repack, supplemental Expat and mpdecimal license texts, FreeType and IJG acknowledgments, and clarified component provenance/Windows runtime terms. Functional bytes unchanged; no new runtime tests.
- Limited PSP Go owner playtest, not a full playthrough or device-wide guarantee.

[Alpha 3 release notes](docs/releases/v0.1.0-alpha.3.md).

## v0.1.0-alpha.2 — Builder Hotfix 2 (2026-12-16)

- Added a separately verified portable encoding fallback for P4CT012 after the affected PC still failed with HF1. Unverified outputs continue to be rejected; runtime b671 is unchanged.
- Clean Full and separate fallback tests passed internally; the affected-PC retest passed P4CT012 but stopped at P4CT017 (Full not completed). Working Alpha 2 installations do not require rebuilding.
- HF2 supersedes HF1 as the downloadable builder. If an installation uses the new portable P4CT012 output, use HF2 or a later compatible builder for updates; older builders may reject it.

## v0.1.0-alpha.2 — Builder Hotfix 1 (2026-12-16)

- Corrected movie-encoding verification failures on some Windows systems without changing accepted media hashes or the b671 runtime.
- Clean Full installation completed internally; the subsequent affected-PC retest still failed at P4CT012. Working Alpha 2 installations do not need rebuilding.
- HF1 superseded the original Builder-017 download and has since been superseded by HF2. See [Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md).

## v0.1.0-alpha.2 — Alpha 2 (2026-12-14)

- Manual Skill Inheritance for Normal, Triangle, Cross, Pentagon and Hexagon fusion, with a native-style skill selector, descriptions, undo/cancel and confirmation.
- Golden-inspired dialogue fast-forward with START/SKIP/STOP, Rush-style four-arrow animation, a custom rewind sound, and start/stop/reactivation during manual dialogue choices.
- Faster dialogue text and local text waits while retaining normal camera, character animation and event timing.
- Targeted rendering, UI and weather corrections, including Dojima Residence, Aiya, Camp minimap visibility, battle help and the Fool MAX effect.
- Reduced redundant rendering work in selected paths, with no claimed hardware FPS gain without measurements.
- Strengthened save, log and exit synchronization; historical storage and heap concerns remain under investigation.
- Corrected navigator callback, compact ring/portrait proportions and natural battle-to-result transitions in selected development tests.
- Redesigned black-and-yellow Windows builder with Full installation, compatible Alpha 1 Update, and optional ISO-generated animated XMB icon with matching original audio.

[Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md). See [Releases](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases) for the published package.

## v0.1.0-alpha.1 — first public alpha (2026-12-08)

- **Runtime b651** restores the 6F label and improves dungeon footstep timing. It retains b650 Castle transition fixes.
- **Presentation** includes widescreen UI adaptations, a clipped minimap, PSP-specific save/load prompts and local XMB customization.
- **Windows builder 0.1.0-preview.9** provides Full and Update workflows, a responsive dark interface, a proportional XMB preview and editable local feedback. FFmpeg/ffprobe and vgmstream come from separate, pinned provider downloads. The published builder uses a TV-themed Windows interface and separate preview-only XMB graphics; actual PSP default artwork is preserved. Local XMB customization is supported.
- **Full installation** retries unstable H.264 output with a deterministic, hash-verified profile. Existing approved movie bytes remain valid for Update. The b651 gameplay runtime is unchanged.
- **Build progress** distinguishes completed phases, measured current work and verified cache reuse. An ISO-check estimate appears when throughput is stable enough.

[Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) record the tested scope and limits. [GitHub release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1) is the authoritative location for downloadable assets.
