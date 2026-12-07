# Third-party notices and provenance

This inventory describes the **0.1.0-preview.8** Windows builder candidate. It records provenance and outstanding distribution work for the binaries and sources included or fetched.

| Component | Role and release status | Source |
| --- | --- | --- |
| dreikk91's original PSP port and Persona4 PORTABLE fork | Baseline and port adaptations. Preserve upstream copyright and license notices for rights-owned MIT contributions. Mixed code and recipes require file-level provenance. | [Original port](https://github.com/dreikk91/persona4-psp), [upstream license scope](https://github.com/dreikk91/persona4-psp/blob/5acd97b16e2a00aa95f6ee8c3ace1b1867b0047a/THIRD_PARTY.md), [development fork](https://github.com/MeMeNT0xMoRii/persona4-portable) |
| Raikaru's Persona 4 decompilation | Fetched separately. The pinned checkout at 363eab8a966d60a9773b45f330f2344329ec4f0a has no root license grant. The referenced source remains outside the project's redistribution scope. | [Reference repository](https://github.com/Raikaru/Persona4-Decompilation) |
| PSPDEV / GCC 15.2.0 / binutils 2.44 / PSPSDK | Windows x64 compiler downloaded on first use. The provider publishes the matching binary and a separate source asset. | [Exact toolchain release](https://github.com/dreikk91/persona4-psp/releases/tag/toolchain-gcc15.2) |
| FFmpeg 9.0.1 essentials (Gyan) | Separate first-run download for media conversion. | [Exact provider release](https://github.com/GyanD/codexffmpeg/releases/tag/9.0.1) |
| PyAV 17.1.0 and bundled FFmpeg libraries | The PyAV vendor build targets FFmpeg 8.1.1 and carries x264/x265. The exact vendor build recipe and upstream source were located. Verify the codec licenses and corresponding source of the binaries independently of the FFmpeg command-line download. | [PyAV](https://github.com/PyAV-Org/PyAV), [FFmpeg licensing and compliance](https://ffmpeg.org/legal.html) |
| vgmstream and its helper DLLs | All 13 packaged decoder files, including its FFmpeg DLLs, match the upstream win64 binary archive. The bundled FFmpeg DLL reports LGPL 2.1 or later. Verify corresponding source and terms for the whole decoder stack. | [Upstream r2168 release](https://github.com/vgmstream/vgmstream/releases/tag/r2168) |
| CPython 3.14.4, Tcl/Tk 8.6, PyInstaller 6.22.3 and hooks 2026.10 | Python and Tcl/Tk runtime, frozen modules and bootstrap. Keep their applicable notices and record dependencies. | [Python](https://www.python.org/), [Tcl/Tk](https://www.tcl.tk/), [PyInstaller](https://pyinstaller.org/) |
| Pillow 12.3.0 and bundled codecs | Image processing. Retain the component and codec notices. | [Pillow](https://github.com/python-pillow/Pillow) |
| meshoptimizer v0.25 and linked compiler runtime | Host geometry helper. Preserve the MIT notice and verify coverage of the GCC runtime exception against the actual build. | [meshoptimizer](https://github.com/zeux/meshoptimizer/tree/v0.25), [GCC Runtime Library Exception](https://www.gnu.org/licenses/gcc-exception-3.1.html) |
| Windows runtime, OpenSSL, and other packaged libraries | The frozen application carries additional DLLs. Verify origin, redistribution terms and notices against the exact archive. | [Microsoft C++ runtime deployment](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files), [OpenSSL](https://www.openssl.org/) |
| Banner, gallery, XMB and Windows artwork | Review display, redistribution and historical revisions individually. The project source license does not extend to artwork. | Respective rights holders |

Original game binaries, extracted assets, generated game data and user saves remain local. See [license scope](LICENSE.md) and [distribution policy](docs/distribution.md).
