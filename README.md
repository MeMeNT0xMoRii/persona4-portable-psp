<p align="center">
  <img src="assets/readme/banner.webp" alt="Persona4 PORTABLE — unofficial native PSP port" width="100%">
</p>

<h1 align="center">Persona4 PORTABLE</h1>
<p align="center">
  <strong>An experimental native port of the original PlayStation 2 version of Persona 4 for the PlayStation Portable.</strong>
</p>
<p align="center">
  <a href="#about-the-project">About</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#installation">Download & installation</a> ·
  <a href="docs/known-issues.md">Known issues</a> ·
  <a href="#help-improve-persona4-portable">Feedback</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#credits">Credits</a>
</p>

> **Alpha 1 — v0.1.0-alpha.1 in private staging.** The owner accepted b651 after a PSP playtest through May in the in-game calendar with no crash or progression blocker. Full installation and Update have passed with Preview.9. The public builder download is pending clearance for required build inputs and artwork. A compatible original Persona 4 PS2 USA disc image is required.
>
> [Installation guide](docs/installation.md) · [Windows builder](docs/windows-builder.md) · [Release notes](docs/releases/v0.1.0-alpha.1.md) · [Known issues](docs/known-issues.md)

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
- **Windows preparation:** private builder previews have been used to create installations locally from an original PS2 ISO. Release-specific builder and hardware validation remain in progress.

The first alpha is not yet a certified complete playthrough. Some graphical glitches, performance drops and stability issues remain under investigation.

### Performance target

The project aims for stable **30 FPS** on original PSP hardware, with **20–30 FPS** as the target range for particularly demanding scenes. These are development targets, not guaranteed frame rates. Emulator results are not treated as PSP hardware benchmarks.

## Screenshots

A selection of screenshots from development builds, showing the custom PSP XMB, widescreen UI, exploration, battles and Persona fusion. These images illustrate the project's current direction; they do not represent a certified final release.

| | |
| --- | --- |
| ![Custom Persona 4 PSP XMB presentation](assets/screenshots/01-xmb.webp)<br>**PSP XMB**<br>Custom icon, background and game information panel | ![Daily life / Dialogue](assets/screenshots/02-school-dialogue.webp)<br>**Daily life / Dialogue**<br>Yasogami classroom — Dialogue box and character portrait |
| ![Town exploration](assets/screenshots/03-shopping-district.webp)<br>**Town exploration**<br>Shopping District, North — Town scenery and field HUD | ![Camp / Persona menu](assets/screenshots/04-camp-persona.webp)<br>**Camp / Persona menu**<br>Persona status — Artwork, stats, affinities and skills |
| ![Dungeon exploration](assets/screenshots/05-dungeon-map.webp)<br>**Dungeon exploration**<br>Yukiko's Castle 1F — Dungeon navigation and minimap | ![Battle / Command menu](assets/screenshots/06-battle-menu.webp)<br>**Battle / Command menu**<br>Battle commands — Party status and enemy encounter |
| ![Velvet Room / Fusion](assets/screenshots/07-velvet-fusion.webp)<br>**Velvet Room / Fusion**<br>Fusion result — Persona stats, skills and Social Link EXP bonus | ![Social Stats](assets/screenshots/08-social-stats.webp)<br>**Social Stats**<br>Character status — Five social stats and radar chart |
| ![Dungeon Navigator](assets/screenshots/09-dungeon-navigator.webp)<br>**Dungeon Navigator**<br>Rise — Party interaction and navigator dialogue | ![Social Links](assets/screenshots/10-social-links.webp)<br>**Social Links**<br>Investigation Team — Arcana, rank and character details |
| ![Shuffle Time](assets/screenshots/11-shuffle-time.webp)<br>**Shuffle Time**<br>Post-battle card selection | ![Battle Action](assets/screenshots/12-battle-action.webp)<br>**Battle Action**<br>Persona attack animation and battle effects |

[Detailed screenshot capture checklist](docs/screenshot-guide.md) — exact scenes, framing and filenames for the final gallery.

## Installation

The Windows preparation tool builds the PSP runtime and prepares game resources locally from your own legally obtained, compatible **Persona 4 (PS2, USA) ISO**. It is not a downloadable copy of the game.

**Download status:** no public Alpha 1 Builder asset is available. See the [Alpha 1 notes](docs/releases/v0.1.0-alpha.1.md) for the current package status.

1. Extract the complete approved Windows x64 builder archive to a local PC folder.
2. Select your compatible original PS2 ISO and a new output folder.
3. Choose **Full installation** and wait until the entire installation has been verified.
4. Copy the complete generated `P4P` folder to `PSP/GAME/` on your PSP.
5. Launch **Persona4 PORTABLE** from the XMB.

The verified update mode checks an existing compatible installation and prepares the matched replacement files in a separate folder. Back up the game folder and saves first. Follow the [update instructions](docs/windows-builder.md#build-and-update).

[Detailed installation guide](docs/installation.md) · [Builder and update guide](docs/windows-builder.md) · [Troubleshooting](docs/troubleshooting.md)

### Help improve the alpha

Encountered a bug, crash, graphical glitch or performance issue? Report it and help improve Persona4 PORTABLE.

[Reporting guide](docs/reporting.md) · [Issue forms](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose) · [Known issues](docs/known-issues.md). Public feedback opens when the repository is released.

### Compatibility

| Platform | Status |
| --- | --- |
| PSP Go | Earlier builds tested on real hardware; device-specific Alpha 1 coverage was not reported |
| PSP-3000 | Earlier builds tested on real hardware; device-specific Alpha 1 coverage was not reported |
| PSP-2000 | 64 MB target platform; release-specific compatibility not established |
| PSP-1000 | 32 MB RAM; not an initial supported target |
| PPSSPP | Used for development and debugging; release-specific tested configuration pending |
| Windows x64 | Packaged builder UI, Full installation and update verified on the staging Windows host |

See [compatibility and testing scope](docs/compatibility.md). No complete playthrough or fixed frame rate is guaranteed.

## Roadmap

### First public alpha

- Stabilize the runtime and address release-critical crashes and progression issues.
- Preserve the original game's look and improve widescreen UI fidelity.
- Continue graphics and performance optimization on actual PSP hardware.
- Complete and validate the Windows builder, installation process and custom XMB options.
- Prepare clear documentation, known issues and a straightforward feedback workflow.

### Planned improvements after the first alpha

| Feature | Direction |
| --- | --- |
| Manual skill inheritance | Optional manual selection of eligible inherited skills during Persona fusion |
| Dialogue fast-forward | A convenient way to advance dialogue more quickly while preserving choices and required input |
| Movement speed options | Explore optional faster field movement without breaking scripted events or game logic |
| Further graphics improvements | Improve effects, textures, lighting and rendering accuracy |
| Performance and stability | Continue optimizing demanding areas, frame pacing, memory use and long-session reliability |
| PSP-1000 feasibility | Investigate whether a viable 32 MB configuration can be achieved |
| Community feedback | Improve bug reporting and usability based on actual player feedback |

These are plans or research directions, not features of the current build. Feasibility, priority and timing depend on development and testing. The original game's behavior remains the reference.

## Help improve Persona4 PORTABLE

This is an early alpha project. Encountered a bug, crash, graphical issue or performance problem? Please report it when feedback channels open. Your feedback helps shape future builds.

The [reporting guide](docs/reporting.md) and [issue forms](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose) are prepared. Check [known issues](docs/known-issues.md) before reporting. Useful reports identify the build, PSP model or emulator configuration, location, reproduction steps and any measured performance. Never upload original game files, personal saves, raw logs or private information.

## Credits

- [dreikk91 / persona4-psp](https://github.com/dreikk91/persona4-psp) — the original PSP port and its contributors; the foundation of this project.
- [Raikaru / Persona4-Decompilation](https://github.com/Raikaru/Persona4-Decompilation) — the PS2 decompilation and its contributors.
- [PSPDEV / PSPSDK](https://github.com/pspdev/pspsdk) — the PSP development toolchain and SDK.
- [MeMeNT0xMoRii / original development fork](https://github.com/MeMeNT0xMoRii/persona4-portable) — project direction, custom presentation, widescreen adaptation, debugging, QA and further development.

Development is substantially AI-assisted, with hands-on hardware testing, reference comparisons, visual design and project decisions led by the maintainer. See [Credits](CREDITS.md), [license scope](LICENSE.md) and [third-party notices](THIRD_PARTY.md). The exact distribution inventory must be completed for the final package.

## Rights and distribution

Persona4 PORTABLE is an unofficial fan project and is not affiliated with or endorsed by Atlus, Sega or Sony. Persona 4 and its associated content belong to their respective rights holders.

No original game ISO, prebuilt game executable, extracted resources or private saves are distributed here. The intended source-build approach requires the user's own compatible disc image. Source and third-party redistribution rights are being reviewed separately. See [distribution policy](docs/distribution.md).


## Project resources

[Changelog](CHANGELOG.md) · [Alpha 1 release notes](docs/releases/v0.1.0-alpha.1.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Community guidelines](CODE_OF_CONDUCT.md)
