# Third-party notices and provenance

This is a release-preparation inventory, **not an audit of the final archive or a completed license bundle**. Exact versions, license texts, copyright notices, source links/build configurations and any required corresponding source must match the components actually distributed.

| Component | Role / status | Source |
| --- | --- | --- |
| dreikk91's PSP port | Original port; MIT only for rights-owned original contributions | [Repository](https://github.com/dreikk91/persona4-psp), [pinned upstream scope notice](https://github.com/dreikk91/persona4-psp/blob/5acd97b16e2a00aa95f6ee8c3ace1b1867b0047a/THIRD_PARTY.md) |
| Raikaru decompilation | External reference historically pinned to 363eab8a966d60a9773b45f330f2344329ec4f0a; upstream notice reports no repository-wide license at inspected pin. No redistribution grant assumed. | [Reference](https://github.com/Raikaru/Persona4-Decompilation/tree/363eab8a966d60a9773b45f330f2344329ec4f0a) |
| Original P4P fork | Preserve authorship, MIT notices for rights-owned work, separate mixed-code review | [Fork](https://github.com/MeMeNT0xMoRii/persona4-portable) |
| PSPDEV / GCC / binutils / newlib / PSPSDK and compiler libraries | Compiler, linker, SDK and packaging; verify exact archive, source and license obligations | [PSPDEV](https://github.com/pspdev), [PSPSDK](https://github.com/pspdev/pspsdk) |
| FFmpeg / PyAV / imageio-ffmpeg if used | Media conversion and libraries; license depends on actual build/features; inventory executable and DLLs separately | [FFmpeg](https://ffmpeg.org/), [PyAV](https://github.com/PyAV-Org/PyAV), [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) |
| vgmstream | Audio decoding; inventory exact binary, libraries and notices | [vgmstream](https://github.com/vgmstream/vgmstream) |
| Python / Tcl/Tk / PyInstaller / hooks | Windows utility and frozen runtime; inspect bundled Python modules and licenses | [Python](https://www.python.org/), [Tcl/Tk](https://www.tcl.tk/), [PyInstaller](https://pyinstaller.org/) |
| Pillow | Image processing | [Pillow](https://github.com/python-pillow/Pillow) |
| meshoptimizer / host helper / linked runtimes | Offline geometry tools; check actual helper compiler and linked components, licenses and source obligations | [meshoptimizer](https://github.com/zeux/meshoptimizer) |
| Other shipped/downloaded dependencies | Identify from actual final manifest; no assumed completeness | Pending final package |
| Screenshots, banner, XMB, fonts and other media | Individual display and distribution rights must be reviewed; not automatically MIT | Respective rights holders |

Original game binaries, extracted assets, generated game data and user saves are outside the project license and must not be distributed. Generated EBOOT contains game-derived material; local generation is not a redistribution permission. The [distribution policy](docs/distribution.md) applies to both the source snapshot and the packaged utility.
