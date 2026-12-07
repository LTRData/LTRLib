# Contributing

LTRLib primarily serves existing and legacy applications. Before adding functionality, check [LTRData/Library](https://github.com/LTRData/Library) for the actively maintained equivalent. Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md).

Keep compatibility fixes focused; identify the affected component, target and public contract, and explain any intentional behavior change. Preserve conditional code, legacy targets, API and package identities. Review stream, native-resource and asynchronous behavior carefully when relevant. Avoid unrelated formatting or wholesale modernization of historical code.

Follow .editorconfig, preserve XML documentation and attribution, add useful documentation to new APIs, and avoid new compiler/analyzer warnings and inconsistent nullable contracts. Provide focused regression evidence and explicitly distinguish compilation from runtime verification. Preserve [LICENSE.txt](LICENSE.txt) and applicable source notices. Do not change versions or publishing policy incidentally.
