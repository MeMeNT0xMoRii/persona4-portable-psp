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
  <a href="#alpha-2-development-preview">Alpha 2 preview</a> ·
  <a href="https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1">Alpha 1 release</a> ·
  <a href="#installation">Installation</a> ·
  <a href="docs/known-issues.md">Known issues</a> ·
  <a href="#help-improve-persona4-portable">Feedback</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#credits">Credits</a>
</p>

> **Alpha 1 — [v0.1.0-alpha.1](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1) is available.** Runtime b651 was played on real PSP hardware through May in the in-game calendar without crashes or progression-blocking issues in that reported session. The Windows builder's Full installation and Update workflows were verified during development. The maintainer has downloaded the published builder and reported a successful functionality test. A compatible original Persona 4 PS2 USA disc image is required. This is an early alpha, not a complete-game certification.
>
> **[Download Windows Builder](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/Persona4-PORTABLE-v0.1.0-alpha.1-Builder.zip)** · [SHA-256 checksum](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt) · [Release notes](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1)
>
> [Installation guide](docs/installation.md) · [Windows builder](docs/windows-builder.md) · [Known issues](docs/known-issues.md) · [X / Twitter @P4Portable](https://x.com/P4Portable)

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
- **Windows preparation:** the Preview.9 preparation path has passed Full installation and Update checks on Windows x64, with a matching b651 native runtime. The public Alpha 1 download was subsequently tested by the maintainer; broader Windows host coverage remains unverified.

The first alpha is not yet a certified complete playthrough. Some graphical glitches, performance drops and stability issues remain under investigation.

### Performance target

The project aims for stable **30 FPS** on original PSP hardware, with **20–30 FPS** as the target range for particularly demanding scenes. These are development targets, not guaranteed frame rates. Emulator results are not treated as PSP hardware benchmarks.

## Alpha 2 development preview

**Alpha 2 is in private pre-release testing — not included in the currently downloadable Alpha 1.** Runtime b671 and Builder-017 have completed development checks and the technical review in the tested scope. Personal build and real PSP acceptance remain pending. The next alpha focuses on quality-of-life features, visual accuracy, performance and stability; release acceptance is still pending.

### Manual Skill Inheritance

Choose eligible inherited skills yourself during Persona fusion instead of repeatedly rerolling the result. The new selector is integrated into the original fusion flow, with a skill list, descriptions, selection preview, undo and confirmation. All five standard fusion methods (Normal, Triangle, Cross, Pentagon and Hexagon) have manual inheritance support. Development tests exercised each method, including confirmation, material consumption and save/reload; final hardware coverage remains limited.

| Hexagon Spread — six Personas | Pentagon Spread — five Personas |
| --- | --- |
| ![Trumpeter with manually selected skills](assets/screenshots/alpha2-msi-hexagon.webp) | ![Black Frost with manually selected skills](assets/screenshots/alpha2-msi-pentagon.webp) |
| Choose eligible inherited skills and review their descriptions. | Selected skills appear in the fusion result preview. |

*Alpha 2 development captures; not part of Alpha 1.*

### Dialogue Fast Forward

Golden-inspired dialogue fast-forward is implemented in development builds. The START SKIP prompt indicates readiness; activating fast-forward displays START STOP, arrows and a rewind-style effect. You can stop fast-forwarding with START, and dialogue choices remain manual. The maintainer confirmed earlier versions in selected real PSP scenes. The b669 candidate adds revised START/SKIP/STOP graphics, a Rush-style four-arrow animation, start/stop and reactivation during manual choices, and a custom rewind sound while active. Normal audio returns when stopped. Text is accelerated, but camera and character animation timing remain at normal speed to avoid animation regressions. Final b671 hardware verification is pending; this is not a global speed boost or a movie-skip feature.

| Ready to fast-forward | Fast-forward active |
| --- | --- |
| ![START SKIP prompt in the Velvet Room](assets/screenshots/alpha2-ff-velvet-ready.webp) | ![START STOP and rewind effect in the Velvet Room](assets/screenshots/alpha2-ff-velvet-active.webp) |
| START SKIP — ready, normal playback | START STOP — active, animated arrows and rewind effect |

*Alpha 2 development captures; not part of Alpha 1.*

[More fast-forward screenshots, including manual dialogue choices](docs/alpha2-development-preview.md#story-scenes-and-manual-choices).

### Other development highlights

- Corrected selected rendering issues in Dojima's house and Aiya.
- Improved weather forecast and day-transition clipping, battle help placement and the Fool Social Link MAX card effect.
- Targeted rendering, caching and particle-processing optimizations; real PSP performance gains still need comparable measurements.
- Additional scene and Camp minimap corrections, restored navigator proportions and natural battle-to-result transitions in selected development tests; revised save/exit write safeguards. Historical memory/storage concerns still require evaluation.
- Optional XMB animated icon and matching original audio generated locally from the user's ISO, with independent animation and description controls. The updated builder uses a new compact black-and-yellow two-column interface and retains XMB customization. Final artwork and hardware acceptance remain pending.

[Detailed Alpha 2 development changes and testing status](docs/alpha2-development-preview.md).

Final acceptance and the publication decision are pending; no release date has been announced. The existing Alpha 1 download remains unchanged.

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

**Download:** [Windows Builder (22.75 MB)](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/Persona4-PORTABLE-v0.1.0-alpha.1-Builder.zip) · [SHA256SUMS.txt](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt) · [Alpha 1 release](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1). Verify the ZIP against its checksum before extracting it. GitHub's automatically generated source-code archives are repository snapshots, not the Windows builder. See the [Alpha 1 notes](docs/releases/v0.1.0-alpha.1.md) for verification details.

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
| PSP Go | Earlier builds tested on real hardware; device-specific Alpha 1 coverage was not reported |
| PSP-3000 | Earlier builds tested on real hardware; device-specific Alpha 1 coverage was not reported |
| PSP-2000 | 64 MB target platform; release-specific compatibility not established |
| PSP-1000 | 32 MB RAM; not an initial supported target |
| PPSSPP | Preview.9 Full output checked in PPSSPP 1.20.4 on Windows (boot, opening movies, Load and Entrance Hall) |
| Windows x64 | Packaged builder UI, Full installation and Update verified on a development Windows host; broader host compatibility untested |

See [compatibility and testing scope](docs/compatibility.md). No complete playthrough or fixed frame rate is guaranteed.

## Roadmap

### Alpha 1 development milestones

- Widescreen adaptations and PSP-specific menus, navigation and save/load presentation.
- Targeted Castle transition stability fixes retained in b651; readable 6F label and improved footstep timing.
- Local Windows source-build preparation with Full installation, compatible Update and customizable XMB artwork.
- Hardware testing, documented limitations and a public issue-reporting workflow.

### Planned improvements after the first alpha

| Feature | Direction |
| --- | --- |
| Manual skill inheritance | Implemented for all five standard fusion methods; final hardware acceptance pending |
| Dialogue fast-forward | Implemented with text acceleration, manual choices and revised visuals; final b671 hardware acceptance pending |
| Movement speed options | Explore optional faster field movement without breaking scripted events or game logic |
| Further graphics improvements | Improve effects, textures, lighting and rendering accuracy |
| Performance and stability | Continue optimizing demanding areas, frame pacing, memory use and long-session reliability |
| PSP-1000 feasibility | Separate experimental 32 MB investigation; compatibility not established |
| Community feedback | Improve bug reporting and usability based on actual player feedback |

These are development features, plans or research directions, not additions to the currently published Alpha 1. Feasibility, priority and timing depend on development and testing. The original game's behavior remains the reference.

## Help improve Persona4 PORTABLE

This is an early alpha project. Encountered a bug, crash, graphical issue or performance problem? Please report it through GitHub Issues. Your feedback helps shape future builds.

Use the [reporting guide](docs/reporting.md) and [issue forms](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose). Follow [@P4Portable on X](https://x.com/P4Portable) for project updates. Check [known issues](docs/known-issues.md) before reporting. Useful reports identify the build, PSP model or emulator configuration, location, reproduction steps and any measured performance. Never upload original game files, personal saves, raw logs or private information.

## Credits

- [dreikk91 / persona4-psp](https://github.com/dreikk91/persona4-psp) — the original PSP port and its contributors; the foundation of this project.
- [Raikaru / Persona4-Decompilation](https://github.com/Raikaru/Persona4-Decompilation) — the PS2 decompilation and its contributors; their own work is made available under [CC0 1.0 Universal](https://github.com/Raikaru/Persona4-Decompilation/blob/124a0ce167084e106588bdfce8c41844fd7b8916/LICENSE), as clarified in [issue #9](https://github.com/Raikaru/Persona4-Decompilation/issues/9#issuecomment-7676442909).
- [PSPDEV / PSPSDK](https://github.com/pspdev/pspsdk) — the PSP development toolchain and SDK.
- [MeMeNT0xMoRii / original development fork](https://github.com/MeMeNT0xMoRii/persona4-portable) — project direction, custom presentation, widescreen adaptation, debugging, QA and further development.

Development is substantially AI-assisted, with hands-on hardware testing, reference comparisons, visual design and project decisions led by the maintainer. See [Credits](CREDITS.md), [license scope](LICENSE.md) and [third-party notices](THIRD_PARTY.md). The exact distribution inventory must match the actual downloadable package.

## Rights and distribution

Persona4 PORTABLE is an unofficial, non-commercial fan project and is not affiliated with or endorsed by Atlus, Sega or Sony. Persona 4 and its associated content belong to their respective rights holders.

The intended distribution is a local preparation utility, not a copy of the game. Do not redistribute an original game ISO, generated game executable, extracted game resources or private saves. On December 13, 2026, Raikaru confirmed that the project's own reconstructed source, tools, configuration and documentation are available under CC0 1.0, including automated pinned downloads and local builds. This does not grant rights to the original game or other third-party material. The exact package and other components still require separate rights and provenance review. See [distribution policy](docs/distribution.md).


## Project resources

[Changelog](CHANGELOG.md) · [Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Community guidelines](CODE_OF_CONDUCT.md)
