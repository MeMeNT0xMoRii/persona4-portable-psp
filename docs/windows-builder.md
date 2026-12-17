# Windows builder — Alpha 3

Runtime **b844**. The Notices01 package reports `0.1.0-alpha.3+builder.2`. Use the complete extracted package and your own supported original PS2 USA ISO.

**Full installation only. Update is disabled.** Select a new output directory on the PC and wait until all preparation phases and verification complete. Copy only the complete output. Verify the download from [the release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.3). See [installation](installation.md).

First-time preparation may fetch pinned compiler, upstream source and media helpers. The original Builder-002 development-host Full (before the documentation-only Notices01 repack) was 7/7 with verified warm native/tool/media caches. First-time dependency acquisition and native replay were tested separately using an earlier packaging variant. The final package's fully cold build and a separate Windows host without D: are unverified. Exact build time varies. The executable and functional files are unchanged in Notices01; no new Full or gameplay run was performed for the repack.

The default cache is `%LOCALAPPDATA%\P4P\Cache`. Press **Ctrl+K** before starting to choose another dedicated, writable cache folder. Keep it separate from the ISO, program and output. If the compiler cache path is too long or contains non-ASCII characters, the builder can prompt for a short ASCII cache folder (maximum 64 characters). Advanced overrides: `--build-cache` and `--native-cache`. Ensure adequate free space on both cache and output drives.

The builder rejects media outputs that do not match approved verification values. A previous Alpha 2 HF2 community retest stopped at P4CT017 after passing P4CT012; Builder-002 has no confirmed fix for that host. Preserve a minimal redacted log excerpt rather than disabling checks or repeatedly retrying. Do not install incomplete output.

## XMB appearance

The default ISO-generated animation and matching audio were checked with the b844 Full; the native runtime matched. Custom XMB image and animation opt-out were not re-tested in this release. Use the default settings for the tested path. The Windows preview is illustrative. Use only artwork you are entitled to use.

## Feedback

Use the feedback/report actions if available and review your report before submission, or use [GitHub Issues](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose). Keep `prepare.log` and the installation receipt locally. Share only necessary reviewed and redacted excerpts. Include builder version, Windows version, CPU model, mode (Full), exact stage, movie/error and whether dependency/cache state was cold or warm.

[Known issues](known-issues.md) · [Reporting](reporting.md) · [Historical Alpha 2 builder guide](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/3a85a34da0792366868ecb0f75a1daa88d8050cf/docs/windows-builder.md).
