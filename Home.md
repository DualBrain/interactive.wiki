Welcome to the interactive wiki!

*NOTE: Will break this up other pages at a later date...*

## Setup

- Need to get a current copy of this repo.
- Need to install latest [node.js](https://nodejs.org/en/).
- Need to also install [PowerShell "Core"](https://github.com/PowerShell/PowerShell).
- Add DisableArcade = 1 to environment variables.

## Microsoft.DotNet.Interactive.CSharp

- This project has been converted VB and now compiles.  Changed what appears to be public-facing information to "visualbasic". Ran into two "road blocks":
  - Microsoft.CodeAnalysis.CSharp.Scripting appears to be referenced through a nuget package - the Microsoft.CodeAnalysis.VisualBasic.Scripting counterpart is MIA (but does appear to exist in the Roslyn project).
  - Although compiled and builds using the build script, not sure how to get it to be "seen" (usable) from Jupyter; guessing this takes places through the **dotnet interactive jupyter install** command - but that command seems to be "hard coded" for C#, F# and Powershell.

## Microsoft.CodeAnalysis.VisualBasic.Scripting

This project does appear to exist in Roslyn and also appears to be functional by testing it from vbi.exe (also in Roslyn).  Somehow this needs to get referenced from the Microsoft.DotNet.Interactive.VisualBasic project (removing the C# counterparts) and then update the Microsoft.DotNet.Interactive.VisualBasic project to utilize the scripting library (instead of the C# counterpart).

It is not possible to simply reference the scripting library as it immediately conflicts with System.* and Microsoft.* due to version differences.

I suppose it might be possible to create a "local" nuget package - but will have to research how to do that.  Even so, it may be problematic as there still might be conflicts with have multiple versions of System.* and Microsoft.*.  Microsoft.DotNet.Interactive.CSharp (netstandard 2.1) is currently targeting 3.8.0 versions and the repo I currently have for roslyn's Microsoft.CodeAnalysis.VisualBasic.Scripting (netstandard 2.0) is targeting 5.x in some cases while in other cases other versioned items - which may or may not be a problem.  Referencing the library directly (from a local roslyn build), though is presenting as a problem; so need to figure out how to handle this.

## Reference

- [.NET Interactive](https://github.com/dotnet/interactive)
- [.NET Interactive is here!](https://devblogs.microsoft.com/dotnet/net-interactive-is-here-net-notebooks-preview-2/)
- [nteract Kernels - .NET Interactive](https://nteract.io/kernels/dotnet)
- [VB Language Spec](https://github.com/dotnet/vblang/blob/master/spec/README.md)
- [Roslyn-based C# Kernel Implementation](https://github.com/dotnet/interactive/blob/main/src/Microsoft.DotNet.Interactive.CSharp/CSharpKernel.cs)
- ['Spec' Conformance](https://github.com/dotnet/interactive/blob/main/src/Microsoft.DotNet.Interactive.Tests/LanguageKernelTests.cs)
- ['Opt into behaviors one gesture at a time' - simplest example is HtmlKernel.](https://github.com/dotnet/interactive/blob/main/src/Microsoft.DotNet.Interactive/HtmlKernel.cs)
- [Create a package using the nuget.exe CLI](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package)
- [Getting Started with Roslyn C# Scripting API](https://itnext.io/getting-start-with-roslyn-c-scripting-api-d2ea10338d2b)
- [CS-Script](https://www.cs-script.net/)