# Third-party notices and provenance

This inventory describes the **0.1.0-preview.9** Windows builder candidate. It records provenance and outstanding distribution work for the binaries and sources included or fetched.

| Component | Role and release status | Source |
| --- | --- | --- |
| dreikk91's original PSP port and Persona4 PORTABLE fork | Baseline and port adaptations. Preserve upstream copyright and license notices for rights-owned MIT contributions. Mixed code and recipes require file-level provenance. | [Original port](https://github.com/dreikk91/persona4-psp), [upstream license scope](https://github.com/dreikk91/persona4-psp/blob/5acd97b16e2a00aa95f6ee8c3ace1b1867b0047a/THIRD_PARTY.md), [development fork](https://github.com/MeMeNT0xMoRii/persona4-portable) |
| Raikaru's Persona 4 decompilation | Fetched separately. The pinned checkout at 363eab8a966d60a9773b45f330f2344329ec4f0a has no root license grant. The referenced source remains outside the project's redistribution scope. | [Reference repository](https://github.com/Raikaru/Persona4-Decompilation) |
| PSPDEV / GCC 15.2.0 / binutils 2.44 / PSPSDK | Windows x64 compiler downloaded on first use. The provider publishes the matching binary and a separate source asset. | [Exact toolchain release](https://github.com/dreikk91/persona4-psp/releases/tag/toolchain-gcc15.2) |
| FFmpeg and ffprobe 9.0.1 essentials (Gyan) | Separate, hash-checked provider archive for media conversion and inspection. | [Exact provider release](https://github.com/GyanD/codexffmpeg/releases/tag/9.0.1) |
| PyAV and bundled FFmpeg libraries | Used by earlier private builder previews. Preview.9 obtains standalone media tools from their providers. | [PyAV](https://github.com/PyAV-Org/PyAV) |
| vgmstream and its helper DLLs | Separate, hash-checked official r2168 Windows x64 archive for AHX decoding, invoked as a command-line process. | [Upstream r2168 release](https://github.com/vgmstream/vgmstream/releases/tag/r2168) |
| CPython 3.14.4, Tcl/Tk 8.6, PyInstaller 6.22.3 and hooks 2026.10 | Python and Tcl/Tk runtime, frozen modules and bootstrap. Keep their applicable notices and record dependencies. | [Python](https://www.python.org/), [Tcl/Tk](https://www.tcl.tk/), [PyInstaller](https://pyinstaller.org/) |
| Pillow 12.3.0 and bundled codecs | Image processing. Retain the component and codec notices. | [Pillow](https://github.com/python-pillow/Pillow) |
| meshoptimizer v0.25 and linked compiler runtime | Host geometry helper. Preserve the MIT notice and verify coverage of the GCC runtime exception against the actual build. | [meshoptimizer](https://github.com/zeux/meshoptimizer/tree/v0.25), [GCC Runtime Library Exception](https://www.gnu.org/licenses/gcc-exception-3.1.html) |
| Windows runtime, OpenSSL, and other packaged libraries | The frozen application carries additional DLLs. Verify origin, redistribution terms and notices against the exact archive. | [Microsoft C++ runtime deployment](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files), [OpenSSL](https://www.openssl.org/) |
| Windows icon and XMB defaults | Preview.9 was tested with different presentation variants. Exact graphics and their rights must be assessed against the actual package; do not assume every variant uses independently drawn assets. | Project artwork and packaged Builder captures |
| Repository banner and gallery | The current banner contains inherited logos and illustrations; its underlying source and permission for public use remain unresolved. Gameplay captures and historical media require their own rights review. | Respective rights holders |

Original game binaries, extracted assets, generated game data and user saves remain local. See [license scope](LICENSE.md) and [distribution policy](docs/distribution.md).
