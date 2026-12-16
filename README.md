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
  <a href="#whats-new-in-alpha-2">What’s new</a> ·
  <a href="#alpha-3-development-preview">Alpha 3 preview</a> ·
  <a href="https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases">Releases</a> ·
  <a href="#installation">Installation</a> ·
  <a href="docs/known-issues.md">Known issues</a> ·
  <a href="#help-improve-persona4-portable">Feedback</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#credits">Credits</a>
</p>

> **Alpha 2 — [v0.1.0-alpha.2](docs/releases/v0.1.0-alpha.2.md)** · Runtime b671. Manual skill inheritance, dialogue fast-forward, rendering and stability work, and the updated XMB-capable Windows builder.
>
> **[Windows Builder — GitHub Releases](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases)** · [Alpha 2 SHA-256 checksum](docs/releases/v0.1.0-alpha.2-SHA256SUMS.txt) · [Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md)
>
> **Alpha 2 is available now.** Released December 14, 2026; Windows Builder Hotfix 2 published December 16, 2026 (runtime b671 unchanged). [Download the Windows Builder (HF2)](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/Persona4-PORTABLE-v0.1.0-alpha.2-Builder019-HF2.zip) or visit the [release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.2).
>
> [Installation guide](docs/installation.md) · [Windows builder](docs/windows-builder.md) · [Known issues](docs/known-issues.md) · [X / Twitter @P4Portable](https://x.com/P4Portable)
>
> The maintainer has approved Alpha 2 for release; detailed PSP model, firmware and individual hardware-test coverage have not been separately reported. A compatible original Persona 4 PS2 USA ISO is required. This is an early alpha. [Alpha 1 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1).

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
- **Windows preparation:** Alpha 2 targets b671 with the updated Windows x64 Full and Update preparation path. See the release notes for exact verification scope.

The project is not yet a certified complete playthrough. Some graphical glitches, performance drops and stability issues remain under investigation.

### Performance target

The project aims for stable **30 FPS** on original PSP hardware, with **20–30 FPS** as the target range for particularly demanding scenes. These are development targets, not guaranteed frame rates. Emulator results are not treated as PSP hardware benchmarks.

## What's new in Alpha 2

- Manual Skill Inheritance for Normal, Triangle, Cross, Pentagon and Hexagon fusion, with a native-style skill selector, descriptions, undo/cancel and confirmation.
- Golden-inspired dialogue fast-forward with START/SKIP/STOP, Rush-style four-arrow animation, a custom rewind sound, and start/stop/reactivation during manual dialogue choices.
- Faster dialogue text and local text waits while retaining normal camera, character animation and event timing.
- Targeted rendering, UI and weather corrections, including Dojima Residence, Aiya, Camp minimap visibility, battle help and the Fool MAX effect.
- Reduced redundant rendering work in selected paths, with no claimed hardware FPS gain without measurements.
- Strengthened save, log and exit synchronization; historical storage and heap concerns remain under investigation.
- Corrected navigator callback, compact ring/portrait proportions and natural battle-to-result transitions in selected development tests.
- Redesigned black-and-yellow Windows builder with Full installation, compatible Alpha 1 Update, and optional ISO-generated animated XMB icon with matching original audio.

### Manual Skill Inheritance

Choose inherited skills instead of rerolling. All five standard fusion methods are supported.

| Hexagon Spread — six Personas | Pentagon Spread — five Personas |
| --- | --- |
| ![Trumpeter with manually selected skills](assets/screenshots/alpha2-msi-hexagon.webp) | ![Black Frost with manually selected skills](assets/screenshots/alpha2-msi-pentagon.webp) |
| Choose eligible inherited skills and review their descriptions. | Selected skills appear in the fusion result preview. |

*Alpha 2 feature screenshots; not part of Alpha 1.*

### Dialogue Fast Forward

Use START to arm, activate or stop fast-forward. Required inputs and dialogue choices remain manual.

| Ready to fast-forward | Fast-forward active |
| --- | --- |
| ![START SKIP prompt in the Velvet Room](assets/screenshots/alpha2-ff-velvet-ready.webp) | ![START STOP and rewind effect in the Velvet Room](assets/screenshots/alpha2-ff-velvet-active.webp) |
| START SKIP — ready, normal playback | START STOP — active, animated arrows and rewind effect |

*Alpha 2 development captures; not part of Alpha 1.*

[More fast-forward screenshots, including manual dialogue choices](docs/alpha2-development-preview.md#story-scenes-and-manual-choices).

[Full Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md) · [Known issues](docs/known-issues.md)

## Alpha 3 development preview

A first look at new quality-of-life features in development for Alpha 3.

| Enemy weakness indicators | Social Stat progress bars |
| --- | --- |
| ![Weakness indicator during skill targeting](assets/screenshots/alpha3-b843-affinity.png) | ![Social Stats chart with progress bars](assets/screenshots/alpha3-b843-social-stats.png) |
| Previously identified weaknesses help when selecting a target. | The status screen displays progress toward the next Social Stat rank. |
| **Social Link dialogue hints** | **Cooking hints** |
| ![Music-note hints alongside Social Link choices](assets/screenshots/alpha3-b843-social-link-hints.png) | ![Cooking choice with a bowl hint](assets/screenshots/alpha3-b843-cooking-hints.png) |
| Music-note indicators provide feedback on available Social Link answers. | A bowl icon highlights a helpful cooking choice. |

*Actual PPSSPP gameplay captures from development build b843. Work in progress; visuals and behavior may change. These features are not included in the currently downloadable Alpha 2 release. PSP hardware verification for this build is pending.*

[Full Alpha 3 development preview](docs/alpha3-development-preview.md) · [Follow development on X](https://x.com/P4Portable)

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

The Windows preparation tool builds the PSP runtime and prepares game resources locally from your own legally obtained, compatible **Persona 4 (PS2, USA) ISO**. It is not a downloadable copy of the game.

**Alpha 2 download:** [Windows Builder HF2 (23.77 MB)](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/Persona4-PORTABLE-v0.1.0-alpha.2-Builder019-HF2.zip) · [SHA256SUMS.txt](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.2/SHA256SUMS.txt) · [Alpha 2 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.2). Verify the ZIP before extraction. GitHub's automatic source archives are not the builder. [Alpha 1 remains available](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1).

1. Extract the entire Windows x64 builder ZIP to a local PC folder.
2. Launch **Persona4 PORTABLE Builder.exe**.
3. Choose **Full installation**, select your compatible original PS2 ISO and a new output folder.
4. Select **Build & prepare** and wait until the entire installation has been verified.
5. Copy the complete generated `P4P` folder to `PSP/GAME/` on your PSP.
6. Launch **Persona4 PORTABLE** from the XMB.

The verified update mode checks an existing compatible installation and prepares the matched replacement files in a separate folder. Back up the game folder and saves first. Follow the [update instructions](docs/windows-builder.md#build-and-update).

[Detailed installation guide](docs/installation.md) · [Builder and update guide](docs/windows-builder.md) · [Troubleshooting](docs/troubleshooting.md)

### Help improve the alpha

Encountered a bug, crash, graphical glitch or performance issue? Report it and help improve Persona4 PORTABLE.

[Reporting guide](docs/reporting.md) · [Issue forms](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose) · [Known issues](docs/known-issues.md).

### Compatibility

| Platform | Status |
| --- | --- |
| PSP Go | 64 MB target; see compatibility for actual test coverage |
| PSP-3000 | 64 MB target; see compatibility for actual test coverage |
| PSP-2000 | 64 MB target; see compatibility for actual test coverage |
| PSP-1000 | 32 MB; not supported by this alpha |
| PPSSPP | Packaged b671 Full output exercised in PPSSPP 1.20.4 |
| Windows x64 | Full and Update checked on development host; broader host compatibility untested |

See [compatibility and testing scope](docs/compatibility.md). No complete playthrough or fixed frame rate is guaranteed.

## Roadmap

### After Alpha 2

| Area | Direction |
| --- | --- |
| Performance and graphics | Investigate further renderer, memory and asset-processing improvements while preserving existing UI and QoL |
| Cutscene fast-forward | Investigate safe broader story acceleration; not part of Alpha 2 |
| UI refinements | Continue adapting remaining menus and card presentation |
| Movement speed | Investigate optional faster movement without breaking scripted events |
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

Development is substantially AI-assisted, with hands-on hardware testing, reference comparisons, visual design and project decisions led by the maintainer. See [Credits](CREDITS.md), [license scope](LICENSE.md) and [third-party notices](THIRD_PARTY.md). The exact distribution inventory must match the actual downloadable package.

## Rights and distribution

Persona4 PORTABLE is an unofficial, non-commercial fan project and is not affiliated with or endorsed by Atlus, Sega or Sony. Persona 4 and its associated content belong to their respective rights holders.

The intended distribution is a local preparation utility, not a copy of the game. Do not redistribute an original game ISO, generated game executable, extracted game resources or private saves. Raikaru's own contributions are available under CC0 1.0, with automated pinned downloads and local builds expressly confirmed. Original game material and other third-party rights remain subject to separate review. See [distribution policy](docs/distribution.md).


## Project resources

[Changelog](CHANGELOG.md) · [Alpha 2 release notes](docs/releases/v0.1.0-alpha.2.md) · [Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Community guidelines](CODE_OF_CONDUCT.md)
