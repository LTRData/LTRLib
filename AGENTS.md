# LTRLib agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

- LTRLib is a legacy compatibility library collection. Many components originated in VB.NET and retain historical names, API behavior and framework requirements. Frequently used, actively developed components have moved to [LTRData/Library](https://github.com/LTRData/Library). Check that repository first for new functionality; do not assume it is a drop-in replacement.
- Preserve the existing component boundaries, target frameworks, conditional compilation, package identities and public API contracts. Do not remove old targets or perform broad modernizations simply because newer runtimes exist.
- Distinguish portable managed helpers from Windows-specific WMI, Win32/NT, COM, desktop UI and native library integrations. Framework compatibility does not establish runtime platform support.
- Pay particular attention to stream semantics, resource ownership, native handle lifetimes, marshaling, and sync/async consistency. Verify affected consumers and target-specific paths before making compatibility changes.
- Follow existing editor configuration and code style. Preserve source attribution and [LICENSE.txt](LICENSE.txt), document public API changes, avoid new compiler warnings and nullable inconsistencies, and keep changes focused.
- Report the precise build/test targets and environments actually exercised. Do not claim Windows-only APIs or historical frameworks were validated by a modern portable build.
