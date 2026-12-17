# Compatibility and testing — Alpha 3

Runtime b844; Windows x64 Builder-002 Notices01 (documentation-only repack). This is an experimental native PSP port of the original USA PS2 game, not Golden.

| Environment | Coverage |
| --- | --- |
| PSP Go | Limited maintainer playtest on reported builder-generated b844; no critical errors reported so far. About 45 minutes of hardware logs reviewed; no complete playthrough or save-safety guarantee. |
| PSP-2000 / PSP-3000 | 64 MB targets; b844 hardware testing not established. |
| PSP-1000 | 32 MB; unsupported. |
| PPSSPP | 1.20.4, packaged b844 Full boot/load/movement/menu smoke; additional targeted development tests. |
| Windows x64 | Original Builder-002 Full 7/7 on development host: verified warm native/tool/media cache. First-use pinned downloads and native replay tested on an earlier packaging variant. Final cold build, independent Windows host without D: and cold-media compatibility unverified. Update disabled. |
| PS2 disc | Compatible USA SLUS-21782; other editions not established. |

Performance target remains stable 30 FPS where possible; actual performance varies significantly. No device-wide, full-playthrough or save compatibility guarantee.

[Release notes](releases/v0.1.0-alpha.3.md) · [Known issues](known-issues.md).
