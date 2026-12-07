# Architecture

See [README.md](README.md) for the full component and framework matrix.

| Component | Responsibility |
| --- | --- |
| [LTRLib](LTRLib) | Aggregate library project with target-dependent component references. |
| [LTRLib40](LTRLib40) | General-purpose legacy managed utilities: streams, collections, text, dates, reflection and networking. The name is historical, not a target-framework restriction. |
| [LTRLib.NativeIo](LTRLib.NativeIo) | Native file, disk, volume, process and compression wrappers, marshaling and resource helpers. |
| [LTRLib.Management](LTRLib.Management) | Windows WMI and generated management wrappers. |
| [LTRLib.CodeCompiler](LTRLib.CodeCompiler) | Historical runtime compilation through CodeDOM providers. |
| [LTRLib.Data.Linq](LTRLib.Data.Linq) | .NET Framework LINQ to SQL and Windows Forms extensions. |
| [LTRLib.Windows](LTRLib.Windows) | Windows desktop helpers, image geotags, legacy graph drawing, Terminal Services and Ghostscript interop. |
| [LTRLib.Windows.Shell](LTRLib.Windows.Shell) | VB.NET shell/dialog helpers and Windows Script Host integration. |
| [TestProject](TestProject) | Focused tests for selected managed helpers. |
| [doc](doc) | Historical Sandcastle documentation projects. |

Package identities are based on project names; namespaces do not necessarily correspond exactly. The aggregate project exposes different sets of components depending on the target framework.

This repository primarily supports legacy consumers. Some components now depend on packages from LTRData/Library, which also contains modern implementations of functionality formerly developed here. Prefer that repository for new development where appropriate, but preserve legacy API and behavioral compatibility here.

Treat native and platform-specific integrations as distinct from portable utilities. In particular WMI, Windows desktop and COM facilities require Windows; Ghostscript interop requires a compatible gsdll32.dll. CodeDOM execution depends on the selected runtime/provider. Do not treat the framework list as a universal platform support matrix.
