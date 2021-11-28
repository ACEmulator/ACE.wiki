## Code 
1. Install Visual Studio 2019
   * [Visual Studio minimum required version - VS Community 2019 16.8](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16)
   * When installing, the minimum required Workloads are:
      * .NET desktop development
   * When installing, the minimum required Individual components are:
      * .NET -> .NET 5.0 Runtime
      * .NET -> .NET Core 3.1 Runtime (LTS)
      * .NET -> .NET Framework 4.7.2 targeting pack
      * .NET -> .NET Framework 4.8 SDK
      * .NET -> .NET SDK
      * Cloud, database, and server -> CLR data types for SQL Server
      * Code tools -> Text Template Transformation
      * Compilers, build tools, and runtimes -> C# and Visual Basic Roslyn compilers
      * Compilers, build tools, and runtimes -> MSBuild
      * Development activities -> C# and Visual Basic
   * When installing, the optional Individual components are:
      * Debugging and testing -> .NET profiling tools
      * Debugging and testing -> Just-In-Time debugger
   * When installing, the optional Individual components required to publish are:
      * .NET desktop development -> Optional -> .NET development tools, which includes:
         * Code tools -> NuGet package manager
         * Development activities -> F# langauge support
2. Copy `ACE.Server\Config.js.example` to `ACE.Server\Config.js` and modify settings, such as passwords, database connections, file paths, and other server settings.
3. Open ACE.sln with Visual Studio and build the solution. Your modified `Config.js` file will be copied to the output folder during the build process.

   
   
## Recommended Tools
* SQLYog [on Github](https://github.com/webyog/sqlyog-community/wiki/Downloads)
* Hex Editor (Hexplorer or 010 Editor are both good)
* ACLogView [on Github](https://github.com/ACEmulator/aclogview)