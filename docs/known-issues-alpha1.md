# Known issues and testing limits

## Observed in b651 development and testing

- Visual issues remain in selected effects and UI states. In the PPSSPP sample, Fusion Forecast showed leftover content on the left when changing to Tomorrow. The Velvet Room showed a bright region near the table and incorrect blue shading on 3D Margaret in the PPSSPP sample. The sampled Agidyne phase showed magenta regions whose alpha/color behavior still needs reference comparison. Other effect, geometry and UI discrepancies remain under investigation.
- Audio checks were partial. Dungeon footstep timing was adjusted. Some diagnostic audio errors occurred in the PPSSPP battle sample, although that sample recorded no underruns. The original Persona-change sound and other individual cues still need hardware listening checks.

## Coverage still open

- A continuous Castle 8F → 7F → 6F run, longer combat sequences, and suspend/resume remain outside the reported route. The owner reported no crash or progression blocker on PSP through May in the in-game calendar. Short PPSSPP samples reached 6F by individual routes, completed battles and exercised Save/Load.
- The PSP-1000's 32 MB configuration, other PS2 editions and complete playthroughs are outside the verified scope. The maintainer reported performance drops and graphical/UI issues during hardware playtesting; precise measurements and scene-specific reproduction remain open. Performance varies by scene and device. See [Compatibility](compatibility.md).

For installation problems see [Troubleshooting](troubleshooting.md). See the [reporting guide](reporting.md) for what to include in a useful report.
