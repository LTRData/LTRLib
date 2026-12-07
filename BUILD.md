# Build and validation

Use the .NET 10 SDK for the current source, and build the specific project and framework needed. See the [README framework matrix](README.md#framework-and-platform-notes) and individual project files.

From the repository root:

```sh
dotnet build LTRLib40/LTRLib40.csproj -c Debug -f net10.0
dotnet build LTRLib.NativeIo/LTRLib.NativeIo.csproj -c Debug -f net10.0
dotnet test TestProject/TestProject.csproj -c Debug -f net10.0
```

Debug avoids automatic package generation; Release builds package the libraries, with LocalNuGetPath controlling the output directory. Floating dependency versions may affect restore reproducibility.

Full multi-target builds require appropriate reference assemblies for the older .NET Framework targets. Windows desktop components need the appropriate Windows tools; build LTRLib.Windows.Shell with Visual Studio/MSBuild on Windows with the Windows Script Host COM type library available. Historical Sandcastle projects require separate tooling and may reference older assemblies.

TestProject targets .NET 8/9/10 and .NET Framework 4.6.2/4.8. Existing tests cover only selected helpers. Add focused regression cases for the affected component where possible; preserve conditional compatibility paths. Native I/O, desktop, WMI and other platform-specific code requires separate validation in suitable environments. Use disposable fixtures for disk or native-resource operations.

Record actual target frameworks, warnings, test results, runtime/platform conditions and any skipped or unavailable targets.
