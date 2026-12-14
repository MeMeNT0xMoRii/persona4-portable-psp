# Alpha 2 — development preview

Updated December 14, 2026 (b671 and Builder-017 acceptance candidate). **Experimental development progress, not release notes for an available build.** The latest public download is [Alpha 1](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1). The summary incorporates development work through b671 and Builder-017. The maintainer's own Full installation and final PSP acceptance are pending. These are not final release notes.

## Quality of life

- Manual Skill Inheritance for all five standard fusion methods: Normal (two Personas), Triangle, Cross, Pentagon and Hexagon. Choose eligible skills within the game's inheritance quota rather than rerolling the result.
- Integrated with Igor's native dialogue and confirmation flow; selected skills appear in the result preview. Scrollable candidate list, skill descriptions, undo/cancel and optional help.
- Preserved native material consumption, rank bonus, level-up and result handling. All five standard methods were exercised in b662 PPSSPP development tests, including selection, confirmation and save/reload; inherited skill use in battle was checked in selected earlier cases. Hardware playtest logs record normal and triple commits. Final b671 hardware coverage and accident/special cases are not fully established.
- Refined the skill picker layout and native typography, including long names, multi-line descriptions, red selected entries and drawing order under frame skip.
- Golden and a [PS2 manual skill inheritance mod](https://gamebanana.com/mods/689633) served as visual references.

| Hexagon Spread — six Personas | Pentagon Spread — five Personas |
| --- | --- |
| ![Trumpeter with manually selected skills](../assets/screenshots/alpha2-msi-hexagon.webp) | ![Black Frost with manually selected skills](../assets/screenshots/alpha2-msi-pentagon.webp) |
| Choose eligible inherited skills and review their descriptions. | Selected skills appear in the fusion result preview. |

*Alpha 2 development captures; not part of Alpha 1.*

### Dialogue Fast Forward

- Golden-inspired START SKIP readiness and START STOP active indicators, revised glyphs, Rush-style four-arrow animation and horizontal rewind effect. Arming alone does not speed up normal playback.
- START can stop and reactivate fast-forward while a dialogue choice is open. Choices, name entry and mandatory confirmations remain manual. Earlier b665 behavior was confirmed in selected PSP scenes; b669, b671 and the latest packaged Full output were exercised in selected PPSSPP tests.
- Faster text reveal/opening and shorter local row waits; automatic advancement in supported dialogue. A custom rewind sound replaces the normal mix while active, including manual-choice pauses, and the normal mix returns on stop/end.
- Additional story timeline, camera and character animation acceleration was reverted for b669 to preserve normal animation timing. No global timescale, complete Golden speed parity, new FMV skip or hardware FPS gain is claimed.
- The final b671 hardware and personal builder acceptance remains pending.

| Ready to fast-forward | Fast-forward active |
| --- | --- |
| ![START SKIP prompt in the Velvet Room](../assets/screenshots/alpha2-ff-velvet-ready.webp) | ![START STOP and rewind effect in the Velvet Room](../assets/screenshots/alpha2-ff-velvet-active.webp) |
| START SKIP — ready, normal playback | START STOP — active, animated arrows and rewind effect |

*Alpha 2 development captures; not part of Alpha 1.*

### Story scenes and manual choices

![Fast-forward active during the station arrival sequence](../assets/screenshots/alpha2-ff-station-active.webp)

*Fast-forward indicator during a story scene without an open text box. Normal character and camera timing is retained.*

| Ready at a dialogue choice | Active at a dialogue choice |
| --- | --- |
| ![START SKIP during the station dialogue choice](../assets/screenshots/alpha2-ff-choice-ready.webp) | ![START STOP during the station dialogue choice](../assets/screenshots/alpha2-ff-choice-active.webp) |
| The player can arm fast-forward. | Choices remain visible and require manual input. |

*Alpha 2 development captures; not part of Alpha 1.*

## Graphics and UI

Development builds include targeted fixes for:

- A missing curtain and incomplete tatami floor rendering in selected Dojima Residence scenes; a dark furniture clipping artifact in a specific story scene.
- Foreground wall occlusion at Aiya; the story meal and regular meal were exercised in development tests. Other meal/weather variations are not all verified.
- TV weekly weather forecast mixed-symbol clipping and selected weather-icon edges; clipping during an animated day transition. Some other weather phases still need corrections.
- Missing animated shine on the Fool Social Link MAX card, retaining the behavior of other cards in tested views.
- Battle item and skill help placement in the tested encounter.
- Targeted Camp minimap visibility correction (enemy point verified), Battle Navigator layout changes and additional Dojima scene and weather clipping fixes. Not all affected navigator or rendering phases have been verified. In b670/b671 the navigator callback and compact portrait/ring proportions were corrected; selected natural Shadow encounters reached Result and field return in PPSSPP. Final PSP confirmation remains pending.

## Performance and stability

- Targeted world geometry packet changes for the Junes Food Court, TV World entrance room and Dojima tatami.
- Reduced redundant static-list recording, fallback work and allocations in selected emulator scenes. More conservative validation of cached geometry, texture state and view-dependent clipping before reuse.
- Reduced redundant clipping-plane calculations and repeated particle projection matrix validation in selected paths. A separate Arcana Chance optimization that worsened frame pacing was not retained.
- Existing Alpha 1 stability safeguards remain part of the development baseline. Selected field, battle, fusion and save/load paths were exercised; a recent hardware log includes a memory guard event that is being investigated.
- Emulator measurements demonstrate reductions in specific operations, not a confirmed increase in PSP FPS. No new fixed frame-rate promise.

## Updated Windows builder

- Standalone Windows x64 preparation with a compatible original USA PS2 ISO and internet access for pinned dependency downloads. Development Full/Update checks reproduced the b671 native payload with an empty native/XMB/tool cache in the first GUI-action test, followed by a Unicode-path Full with validated cache; gameplay media caches were reused. A fully cold media build and a separate PC are not yet established.
- Full and compatible Alpha 1 Update, verified resources and preservation of additional save/configuration files in the tested update copies.
- Redesigned black-and-yellow two-column Windows interface, preserving the XMB preview and customization; optional ISO-generated XMB animated icon with matching original audio. PIC0 and animation can be selected independently; custom XMB artwork is supported.
- Final personal Full build and PSP XMB playback are still being checked.

## Work still in progress

- Final hardware checks of manual inheritance and dialogue fast-forward, including audio, choices and normal character motion.
- Evaluation of historical save/storage and heap-guard concerns. Save/exit write safeguards have been strengthened and tested in isolated emulator profiles, but the original incidents have not been proven resolved.
- Further navigator portraits and low-HP prompts, minimap visibility, weather, fusion effects, battle ground and Persona effects, lighting, scene occlusion and other remaining rendering/UI issues.
- More performance and stability work, followed by final hardware and Windows builder validation.
- Optional faster movement remains a future direction, not a confirmed Alpha 2 feature.
- PSP-1000 support is a separate experimental 32 MB investigation, not a supported Alpha 2 configuration.

Final release notes, download, compatibility claims and known issues will be updated after the actual release candidate and builder have been tested. There is no Alpha 2 download or release date announced here.
