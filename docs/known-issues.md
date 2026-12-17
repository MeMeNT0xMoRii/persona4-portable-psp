# Known issues and testing limits — Alpha 3

Runtime b844, Builder-002 Notices01. Experimental alpha.

- **Full installation only:** Alpha 3 does not support Update from Alpha 1 or Alpha 2. Use a fresh local output and keep independent backups of the old game folder and saves. Never mix payloads.
- **Windows/media verification:** the earlier Alpha 2 HF2 community retest got past P4CT012 but stopped at P4CT017. Builder-002 verifies all 23 reference movies on the development host using verified warm media; four movies have approved alternative outputs and 19 do not. A different encode is rejected rather than silently accepted. The reported P4CT017 failure is not resolved, and independent clean Windows installations have not been established. If preparation stops, preserve the redacted error; do not repeatedly restart or bypass checks.
- **Windows cache:** the new per-user default does not require the developer's drive. A separate Windows host without D: and a fully cold build of the final package are not yet tested. For path constraints use the documented cache selection; report exact errors.
- **Storage/save safety:** historical data-loss and storage/heap concerns are not conclusively resolved. Use healthy storage, external save backups and test copies. Stop on missing data, storage errors or unexpected save failures.
- **Stability and progression:** historical scene-specific heap/GE and progression issues remain under investigation. A full natural playthrough has not been certified.
- **Performance:** substantial scene-dependent slowdowns, especially in battles, effects, and some field scenes, are still possible. No guaranteed 30 FPS. Skinning/cache pressure and audio diagnostic errors were observed in a hardware log; the latter's audible impact is not established.
- **Graphics/UI:** maintainer observations include incorrectly presented fusion beams (including multi-fusion), overbright character lighting in some scenes, misplaced Social Link markers, a camera obstruction during a phone call, and hint-icon alignment. Some card, battle and effect cases remain untested.
- **QoL coverage:** Faster Walking applies only to currently supported town routes, not every real-world area. Dialogue and cooking hints cover verified choices only, and some choices will remain unmarked. New hints do not change game scoring or automatically select a response. Dialogue Fast Forward from Alpha 2 does not accelerate all scripted animations or movies.
- **Compatibility:** PSP-1000 is unsupported; PSP-2000/3000 are target models but not independently validated on b844. Other disc editions are not established.

[Installation troubleshooting](troubleshooting.md) · [Reporting guide](reporting.md) · [Historical Alpha 2 issues](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/3a85a34da0792366868ecb0f75a1daa88d8050cf/docs/known-issues.md) · [Alpha 1 issues](known-issues-alpha1.md).
