# Compatibility and testing — Alpha 2

Runtime b671; Windows x64 builder. This is an early experimental native PSP port of the original USA PS2 game, not Golden.

| Environment | Coverage |
| --- | --- |
| PSP Go / PSP-2000 / PSP-3000 | 64 MB target models. The maintainer has approved Alpha 2 for release; detailed PSP model, firmware and individual hardware-test coverage have not been separately reported. |
| PSP-1000 | 32 MB; unsupported by this alpha. Separate experiment only. |
| PPSSPP | 1.20.4 development tests from packaged Full output: boot, load, natural battle-to-result transitions, dialogue FF and one manual inheritance fusion. Earlier development tests covered save/reload. |
| Windows x64 | GUI-action Full with initially empty native/XMB/tool caches, Unicode-path Full and compatible Update tested on development host. HF2 completed a clean Full media build and compatible Update on the development host, with separate verified P4CT012 fallback tests. Independent clean PC/VM and originally affected-PC confirmation not established. |
| PS2 disc | Compatible USA SLUS-21782; other regions, modified images and UNDUB editions not established. |

Performance target: stable 30 FPS where possible; demanding scenes can be slower. No complete playthrough or device-wide compatibility guarantee. See [release notes](releases/v0.1.0-alpha.2.md) and [known issues](known-issues.md).
