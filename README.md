<p align="center">
  <img src="assets/readme/banner.webp" alt="Persona4 PORTABLE — unofficial native PSP port" width="100%">
</p>

<h1 align="center">Persona4 PORTABLE</h1>
<p align="center">
  <strong>An unofficial, non-commercial fan project bringing the original PlayStation 2 version of Persona 4 to the PlayStation Portable.</strong>
</p>
<p align="center">
  <a href="#about-the-project">About</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#whats-new-in-alpha-3">What’s new</a> ·
  <a href="#alpha-3-development-preview">Alpha 3 screenshots</a> ·
  <a href="https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases">Releases</a> ·
  <a href="#installation">Installation</a> ·
  <a href="docs/known-issues.md">Known issues</a> ·
  <a href="#help-improve-persona4-portable">Feedback</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#credits">Credits</a>
</p>

> **Alpha 3 — [v0.1.0-alpha.3](docs/releases/v0.1.0-alpha.3.md)** · Runtime b844 · Released December 17, 2026 · Experimental alpha · **Full installation only**.
>
> [Windows Builder-002 Notices01](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip) · [SHA-256 checksum](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip.sha256) · [Release notes](docs/releases/v0.1.0-alpha.3.md) · [Release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.3)
>
> Tested on the development Windows host and in PPSSPP; the maintainer has begun PSP Go playtesting without reported critical errors so far. Independent clean-host installation, broader hardware compatibility and complete playthrough remain unverified. A prior movie-verification failure on an affected PC remains unresolved.
>
> [Installation](docs/installation.md) · [Windows builder](docs/windows-builder.md) · [Known issues](docs/known-issues.md) · [Compatibility](docs/compatibility.md) · [Reporting guide](docs/reporting.md) · [Alpha 2 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.2) · [X / Twitter @P4Portable](https://x.com/P4Portable)

## About the project

Persona4 PORTABLE brings the original PS2 release of *Shin Megami Tensei: Persona 4* to the PSP as a native game port, rather than running the game through a PS2 emulator.

The project started as a fork of [dreikk91's Persona 4 PSP port](https://github.com/dreikk91/persona4-psp), which is based on [Raikaru's Persona 4 decompilation](https://github.com/Raikaru/Persona4-Decompilation). Since then, it has taken its own development direction, with extensive work on widescreen UI, graphical fidelity, performance, stability and PSP-specific presentation.

The goal is to preserve the original game's atmosphere, mechanics and visual identity while making it feel like a natural PSP title. Persona 4 Golden serves as a visual reference for adapting the original 4:3 interface to the PSP's widescreen display — this is a port of the original PS2 game, not a port of Golden.

## Development progress

- **Native PSP gameplay:** earlier development builds have demonstrated daily life, dungeon exploration, battles and Velvet Room features on real PSP hardware.
- **Widescreen UI:** numerous menus, dialogue layouts, portraits, battle interfaces and other UI elements have been adapted for the PSP display, using the PS2 original and Golden as visual references.
- **Custom PSP presentation:** project-specific XMB title and artwork, with local appearance customization in the experimental Windows preparation tool.
- **Graphics and performance:** ongoing renderer, texture, effect, memory and frame-pacing improvements, with an emphasis on preserving visual quality.
- **Stability and testing:** iterative hardware and PPSSPP testing, crash investigation, save/load checks and regression fixes.
- **Windows preparation:** Alpha 3 targets b844 with Builder-002, Full installation only. See the release notes for exact verification scope.

The project is not yet a certified complete playthrough. Some graphical glitches, performance drops and stability issues remain under investigation.

### Performance target

The project aims for stable **30 FPS** on original PSP hardware, with **20–30 FPS** as the target range for particularly demanding scenes. These are development targets, not guaranteed frame rates. Emulator results are not treated as PSP hardware benchmarks.

## What's new in Alpha 3

- **Portable Extras:** access optional QoL settings from the in-game Config menu, including Faster Walking on supported town routes, difficulty selection in supported gameplay states, and a read-only monthly calendar.
- **School Hints:** optional markers for verified classroom and exam answers.
- **Social Link Hints:** optional music-note rankings for supported dialogue choices, with locked-choice indicators and heart markers for selected verified relationship choices.
- **Cooking Hints:** optional bowl markers for supported recipes.
- **Affinity Assist:** optional weakness indicators for appropriate skills and targets, based only on previously discovered enemy weaknesses.
- **Social Stat progress:** progress bars and remaining points to the next rank (or MAX) in the protagonist's status screen.
- **Presentation and runtime:** further widescreen UI, card/fusion and battle presentation refinements, selected field/battle transition fixes, and targeted memory/cache and rendering improvements. Performance and stability are still in development.

[Full Alpha 3 release notes](docs/releases/v0.1.0-alpha.3.md) · [Alpha 2 release notes (historical)](docs/releases/v0.1.0-alpha.2.md) · [Alpha 2 feature screenshots](docs/alpha2-development-preview.md)

## Alpha 3 development preview

Selected quality-of-life features captured during Alpha 3 development.

| Enemy weakness indicators | Social Stat progress bars |
| --- | --- |
| ![Weakness indicator during skill targeting](assets/screenshots/alpha3-b843-affinity.png) | ![Social Stats chart with progress bars](assets/screenshots/alpha3-b843-social-stats.png) |
| Previously identified weaknesses help when selecting a target. | The status screen displays progress toward the next Social Stat rank. |
| **Social Link dialogue hints** | **Cooking hints** |
| ![Music-note hints alongside Social Link choices](assets/screenshots/alpha3-b843-social-link-hints.png) | ![Cooking choice with a bowl hint](assets/screenshots/alpha3-b843-cooking-hints.png) |
| Music-note indicators provide feedback on available Social Link answers. | A bowl icon highlights a helpful cooking choice. |

*Archived PPSSPP gameplay captures from development build b843, not new screenshots of b844. Final b844 includes further polish; these images do not establish PSP hardware verification.*

[Full screenshot gallery](docs/alpha3-development-preview.md) · [Follow development on X](https://x.com/P4Portable)

## Screenshots

A selection of screenshots from development builds, showing the widescreen UI, exploration, battles and Persona fusion. These images illustrate the project's current direction; they do not represent a certified final release.

| | |
| --- | --- |
| ![Daily life / Dialogue](assets/screenshots/02-school-dialogue.webp)<br>**Daily life / Dialogue**<br>Yasogami classroom — Dialogue box and character portrait | ![Town exploration](assets/screenshots/03-shopping-district.webp)<br>**Town exploration**<br>Shopping District, North — Town scenery and field HUD |
| ![Camp / Persona menu](assets/screenshots/04-camp-persona.webp)<br>**Camp / Persona menu**<br>Persona status — Artwork, stats, affinities and skills | ![Dungeon exploration](assets/screenshots/05-dungeon-map.webp)<br>**Dungeon exploration**<br>Yukiko's Castle 1F — Dungeon navigation and minimap |
| ![Battle / Command menu](assets/screenshots/06-battle-menu.webp)<br>**Battle / Command menu**<br>Battle commands — Party status and enemy encounter | ![Velvet Room / Fusion](assets/screenshots/07-velvet-fusion.webp)<br>**Velvet Room / Fusion**<br>Fusion result — Persona stats, skills and Social Link EXP bonus |
| ![Social Stats](assets/screenshots/08-social-stats.webp)<br>**Social Stats**<br>Character status — Five social stats and radar chart | ![Dungeon Navigator](assets/screenshots/09-dungeon-navigator.webp)<br>**Dungeon Navigator**<br>Rise — Party interaction and navigator dialogue |
| ![Social Links](assets/screenshots/10-social-links.webp)<br>**Social Links**<br>Investigation Team — Arcana, rank and character details | ![Battle Action](assets/screenshots/12-battle-action.webp)<br>**Battle Action**<br>Persona attack animation and battle effects |

[Detailed screenshot capture checklist](docs/screenshot-guide.md) — exact scenes, framing and filenames for the final gallery.

## Installation

The local Windows preparation utility requires a compatible, legally obtained original Persona 4 PS2 USA ISO. No prebuilt game download is provided.

**Alpha 3 download:** [Windows Builder-002 Notices01 (22.82 MB)](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip) · [SHA-256 file](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.3/Persona4-PORTABLE-v0.1.0-alpha.3-Builder002-Notices01.zip.sha256) · [Release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.3)

1. Download the Windows builder ZIP and its `.zip.sha256` checksum file from the release page. GitHub's automatic source archives are not the builder.
2. Verify the SHA-256, extract the complete ZIP into a fresh local Windows folder and keep all companion files together.
3. Open **Persona4 PORTABLE Builder.exe**, choose **Full installation**, select a compatible legally obtained original Persona 4 PS2 USA ISO (SLUS-21782), and a fresh local output folder. Keep the default XMB settings for the tested path. The default cache is `%LOCALAPPDATA%\P4P\Cache`; press Ctrl+K before starting to select another drive or dedicated folder.
4. Choose **Build & prepare**. Wait for all 7 phases and Ready. Never transfer an incomplete output; do not bypass verification. Internet access is needed for first-time pinned dependency downloads.
5. Back up your saves externally and your existing installation. Copy the complete generated `P4P` folder into `PSP/GAME/` on healthy storage in a supported 64 MB RAM PSP, then safely disconnect. Use backed-up copies for testing.

The tested installation occupies approximately 5.95 GB. Alpha 3 does not provide in-place upgrades; retain a backup of your old installation and saves. [Detailed guide](docs/installation.md) · [Troubleshooting](docs/troubleshooting.md).

### Compatibility

| Platform | Status |
| --- | --- |
| PSP Go | Maintainer's limited b844 playtest; no critical errors reported so far |
| PSP-2000 / PSP-3000 | 64 MB targets; b844 hardware validation not established |
| PSP-1000 | 32 MB; unsupported |
| PPSSPP | Packaged b844 Full output exercised in 1.20.4 |
| Windows x64 | Final development-host Full with verified warm native/tool/media caches; final cold build and independent clean-host testing open |

[Compatibility and testing scope](docs/compatibility.md) · [Known issues](docs/known-issues.md).

## Roadmap

### After Alpha 3

| Area | Direction |
| --- | --- |
| Performance and graphics | Investigate further renderer, memory and asset-processing improvements while preserving existing UI and QoL |
| Cutscene fast-forward | Investigate safe broader story acceleration; not included in Alpha 3 |
| UI refinements | Continue improving fusion, lighting, hint alignment and other presentation issues |
| Movement speed | Expand supported Faster Walking routes safely, without affecting scripted events or TV World |
| Stability | Investigate outstanding storage and memory issues and long-session behavior |
| PSP-1000 | Separate experimental 32 MB investigation; no support promise |

These are future directions, not release commitments.

## Help improve Persona4 PORTABLE

This is an early alpha project. Encountered a bug, crash, graphical issue or performance problem? Please report it through GitHub Issues. Your feedback helps shape future builds.

Use the [reporting guide](docs/reporting.md) and [issue forms](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose). Follow [@P4Portable on X](https://x.com/P4Portable) for project updates. Check [known issues](docs/known-issues.md) before reporting. Useful reports identify the build, PSP model or emulator configuration, location, reproduction steps and any measured performance. Never upload original game files, personal saves, raw logs or private information.

## Credits

- [dreikk91 / persona4-psp](https://github.com/dreikk91/persona4-psp) — the original PSP port and its contributors; the foundation of this project.
- [Raikaru / Persona4-Decompilation](https://github.com/Raikaru/Persona4-Decompilation) — the PS2 decompilation and its contributors; their own work is available under [CC0 1.0](https://github.com/Raikaru/Persona4-Decompilation/blob/124a0ce167084e106588bdfce8c41844fd7b8916/LICENSE), as clarified in [issue #9](https://github.com/Raikaru/Persona4-Decompilation/issues/9#issuecomment-7676442909).
- [PSPDEV / PSPSDK](https://github.com/pspdev/pspsdk) — the PSP development toolchain and SDK.
- [MeMeNT0xMoRii / original development fork](https://github.com/MeMeNT0xMoRii/persona4-portable) — project direction, custom presentation, widescreen adaptation, debugging, QA and further development.

Development is substantially AI-assisted, with hands-on hardware testing, reference comparisons, visual design and project decisions led by the maintainer. See [Credits](CREDITS.md), [license scope](LICENSE.md) and [third-party notices](THIRD_PARTY.md). See the component notices included in the published Notices01 archive.

## Rights and distribution

Persona4 PORTABLE is an unofficial, non-commercial fan project and is not affiliated with or endorsed by Atlus, Sega or Sony. Persona 4 and its associated content belong to their respective rights holders.

The intended distribution is a local preparation utility, not a copy of the game. Do not redistribute an original game ISO, generated game executable, extracted game resources or private saves. Raikaru's own contributions are available under CC0 1.0, with automated pinned downloads and local builds expressly confirmed. Original game material and other third-party rights remain subject to separate review; the publication does not establish complete rights clearance. See [distribution policy](docs/distribution.md).


## Project resources

[Changelog](CHANGELOG.md) · [Alpha 3 release notes](docs/releases/v0.1.0-alpha.3.md) · [Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md) · [Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Community guidelines](CODE_OF_CONDUCT.md)
