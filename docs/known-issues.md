# Known issues and testing limits — Alpha 2

- **Windows builder:** HF1 did not resolve the reported P4CT012 movie verification failure on the affected PC. HF2 adds a verified portable encoding fallback and is the current download; its success on the affected PC remains unconfirmed. Other movie verification failures remain possible. Update still requires a compatible installation; use Full if the builder requires it, preserving your existing installation and saves. If an installation uses the new portable P4CT012 output, use HF2 or a later compatible builder for updates; older builders may reject it.
- **Storage/save safety:** a data-loss incident occurred in an earlier private b662 build; its cause has not been conclusively identified. b663/b664 strengthened save, log and exit synchronization, with isolated emulator checks. This is not a proven resolution on real PSP storage. Keep external backups of saves, use healthy storage, and stop if data goes missing or storage errors appear.
- **Memory/stability:** the historical F006_002 heap-boundary incident and the navigator-related guarded-free signature remain unresolved; the latter's call site has been identified, but pointer ownership and root cause are still open. Intermittent crashes or progression issues remain possible. Report the exact scene, version and reproduction steps; do not repeatedly risk an only save.
- **Graphics/UI:** remaining issues include certain fusion beam phases, battle floor and effects, lighting, navigator and weather phases, and other scene-specific rendering discrepancies. Targeted fixes are not a claim of complete graphical parity.
- **Dialogue FF:** accelerates supported dialogue and text waits, not all camera/character animations, story timelines or movies. Required inputs remain manual. Selected cases exercised in development; detailed final hardware coverage is not separately reported.
- **Performance:** scene-dependent drops and frame skipping may occur. No guaranteed 30 FPS.
- **Compatibility:** PSP-1000, other PS2 editions and complete playthroughs are not established. HF2 completed a clean Full build on the development host; independent Windows host coverage remains limited.

The maintainer has approved Alpha 2 for release; detailed PSP model, firmware and individual hardware-test coverage have not been separately reported.

[Installation troubleshooting](troubleshooting.md) · [Reporting guide](reporting.md) · [Alpha 1 historical known issues](known-issues-alpha1.md)
