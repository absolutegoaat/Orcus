# Orcus 1.9.1 Source Code 

## Compiling the Project

### Prerequisites

Use Visual Studio with the following .NET Framework targeting packs/developer packs installed:

- .NET Framework 3.5 developer tools
- .NET Framework 4 targeting pack
- .NET Framework 4.5 targeting pack
- .NET Framework 4.6 targeting pack
- .NET Framework 4.6.1 Developer Pack

The .NET Framework 3.5 Windows feature may also be required at runtime. Installing .NET Framework 4.8 is generally sufficient for running applications targeting older .NET Framework 4.x versions, but the exact targeting packs are required to compile this solution.

Restore the repository's NuGet packages before building. If package restore is disabled, use **Tools > NuGet Package Manager > Package Manager Settings > General** and enable automatic package restore.

### Build Configuration

1. Open the solution in Visual Studio.
2. Select **Release** and **Any CPU** in the configuration toolbar. (IMPORTANT!!)
3. Open **Build > Configuration Manager** and ensure these projects are selected for build:
   - `Orcus`
   - `Orcus.Administration.Resources`
   - `Orcus.Administration.ViewModels`
   - `Orcus.Administration`
   - `Orcus.Test`
4. Verify the project build order under **Project > Project Build Order**. The important dependency order is:

   `Orcus` → `Orcus.Administration.Resources` → `Orcus.Administration.ViewModels` → `Orcus.Administration` → `Orcus.Test`

   I recommend building the project in that specific order then rebuild the entire solution.

### Recommended Build Procedure

Build the solution using **Build > Rebuild Solution** the first time, or after deleting generated output.

Then use **Build > Build Solution** for subsequent incremental builds. If XAML reports that types such as `ViewData` or `DataManagerViewModel` do not exist, first verify that `Orcus.Administration.ViewModels.dll` was successfully generated before changing XAML namespaces.

### Release Post-build Scripts

Some Release configurations invoke these scripts:

- `signApp.bat` at the repository root
- `Orcus.Server.CommandLine\ILMerge.bat`

If the scripts are present, leave the post-build events enabled. If they are not required for local development, disable the related commands under each project's **Project Properties > Build Events > Post-build event**. These scripts are used for signing and packaging and are not required for ordinary local debugging.

### Troubleshooting

- If Visual Studio reports that reference assemblies for `.NETFramework,Version=v4.0` are missing, install the .NET Framework 4 targeting pack.
- If `Orcus.Administration.Resources` reports that `..\Orcus\bin\Release\NET40\Orcus.exe` is missing, rebuild `Orcus` first and verify that the file exists.
- If `CS0006` reports missing metadata files, fix the first failed project in the build output; dependent projects will fail until their referenced assemblies are created.
- If old XAML errors remain after a successful dependency build, select **Build > Clean Solution**, close and reopen Visual Studio, and then select **Build > Rebuild Solution**.
- Warnings about unused variables or vulnerable legacy NuGet packages do not necessarily prevent compilation, but the package vulnerabilities should be addressed before production use.

### Running and Testing

After a successful build, use **Debug > Start Without Debugging** to run the configured startup project. Run tests with **Test > Run All Tests**.
