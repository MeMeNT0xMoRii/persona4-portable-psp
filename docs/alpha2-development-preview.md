# Alpha 2 — development preview

Updated December 9, 2026. **Experimental development progress, not release notes for an available build.** The latest public download is [Alpha 1](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1). The changes below are recorded from the Alpha 2 development work through the current tested development build, b660. They may change before release; further testing is underway.

## Quality of life

- Manual Skill Inheritance for supported normal (two-Persona) and triple fusions: choose eligible skills within the game's inheritance quota rather than rerolling the result.
- Integrated with Igor's native dialogue and confirmation flow; selected skills appear in the result preview. Scrollable candidate list, skill descriptions, undo/cancel and optional help.
- Preserved the native material consumption, rank bonus, level-up and result handling in the tested paths. Normal and triple fusions, selected skills surviving save/reload and inherited skill use in battle have been exercised in PPSSPP. Hardware playtest logs also record normal and triple selection commits and successful save/load operations; final all-method validation remains open.
- Refined the skill picker layout and native typography, including long names, multi-line descriptions, red selected entries and drawing order under frame skip.
- Golden and a [PS2 manual skill inheritance mod](https://gamebanana.com/mods/689633) served as visual references.

![Manual Skill Inheritance during triple fusion, showing the skill list and description panel](../assets/screenshots/alpha2-manual-skill-inheritance.webp)

*Alpha 2 development preview — manual skill selection during triple fusion. Not included in the currently downloadable Alpha 1.*

## Graphics and UI

Development builds include targeted fixes for:

- A missing curtain and incomplete tatami floor rendering in selected Dojima Residence scenes; a dark furniture clipping artifact in a specific story scene.
- Foreground wall occlusion at Aiya; the story meal and regular meal were exercised in development tests. Other meal/weather variations are not all verified.
- TV weekly weather forecast mixed-symbol clipping and selected weather-icon edges; clipping during an animated day transition. Some other weather phases still need corrections.
- Missing animated shine on the Fool Social Link MAX card, retaining the behavior of other cards in tested views.
- Battle item and skill help placement in the tested encounter.

## Performance and stability

- Targeted world geometry packet changes for the Junes Food Court, TV World entrance room and Dojima tatami.
- Reduced redundant static-list recording, fallback work and allocations in selected emulator scenes. More conservative validation of cached geometry, texture state and view-dependent clipping before reuse.
- Reduced redundant clipping-plane calculations and repeated particle projection matrix validation in selected paths. A separate Arcana Chance optimization that worsened frame pacing was not retained.
- Existing Alpha 1 stability safeguards remain part of the development baseline. Selected field, battle, fusion and save/load paths were exercised; a recent hardware log includes a memory guard event that is being investigated.
- Emulator measurements demonstrate reductions in specific operations, not a confirmed increase in PSP FPS. No new fixed frame-rate promise.

## Work still in progress

- Extend manual inheritance to four-, five- and six-Persona fusion, with complete confirmation, material consumption and save/reload checks.
- Golden-inspired dialogue fast-forward with explicit start/stop controls and manual choices; not yet confirmed as implemented.
- Further navigator portraits and low-HP prompts, minimap visibility, weather, fusion effects, battle ground and Persona effects, lighting, scene occlusion and other remaining rendering/UI issues.
- More performance and stability work, followed by final hardware and Windows builder validation.
- Optional faster movement remains a future direction, not a confirmed Alpha 2 feature.
- PSP-1000 support is a separate experimental 32 MB investigation, not a supported Alpha 2 configuration.

Final release notes, download, compatibility claims and known issues will be updated after the actual release candidate and builder have been tested. There is no Alpha 2 download or release date announced here.
