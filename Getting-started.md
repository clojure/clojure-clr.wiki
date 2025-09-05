# Getting started

There are distinct ways of getting started for .Net Core 3.1 and .Net 5/6 versus .Net Framework 4.6.2 (and later).

## Getting an executable (REPL) for .Net 6.0 and up

The easiest and recommended method is to install `ClojureCLR` as a `dotnet` tool.  Or you can get a zip from Sourceforge and do whatever you like. 

### Installing ClojureCLR as a dotnet tool

There is a `Nuget` package of `Clojure.Main` as an installable tool.
Tools can be installed globally or locally.  I'll discuss global installation here.

> `dotnet tool install -g Clojure.Main`

If you are installing a pre-release version (or want an older version) you will need to provide the version explicitly, e.g., 

> `dotnet tool install -g --version 1.11.0-alpha1 Clojure.Main`
> `dotnet tool install -g --version 1.11.0-beta1 Clojure.Main`

as appropriate.

For a regular release, if you have a previous release installed, you might be able to do:

> `dotnet tool update -g Clojure.Main`

Then you can start the REPL via:

>  `Clojure.Main`

(Case-sensitive on *nix systems, apparently.)

See [_Tutorial: Install and use a .NET global tool using the .NET CLI_](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools-how-to-use) and  [_Tutorial: Install and use a .NET local tool using the .NET CLI_](https://docs.microsoft.com/en-us/dotnet/core/tools/local-tools-how-to-use) for more details on installing, updating, local vs global, etc. for dotnet tools.

### Installing ClojureCLR from a zip:

From [https://sourceforge.net/projects/clojureclr/](https://sourceforge.net/projects/clojureclr/), download the appropriate version for the desired framework, e.g., 

>    clojure-clr-1.10.0-Release-netcoreapp3.1.zip  
>    clojure-clr-1.10.0-Release-net5.0.zip 
>    clojure-clr-1.10.0-Release-net6.0.zip 

Unzip it somewhere, put that place in your path if you like.  You can start the REPL via either one of:

>   `Clojure.Main.exe`                    -- this is a Windows-only executable  
>   `dotnet Clojure.Main.dll`             -- should work in all platforms
   
Note that there is no Clojure.Compile.exe for these frameworks.

## Getting an executable (REPL) for .Net Framework (4.6.2 and later)

From [https://sourceforge.net/projects/clojureclr/](https://sourceforge.net/projects/clojureclr/), download the appropriate version for the desired framework, e.g.,

>   `clojure-clr-1.10.0-Release-net4.6.2.zip`  

Unzip it somewhere, put that in your path if you like.  You can run either of

>   `Clojure.Main461.exe`   
>   `Clojure.Compile.exe`              -- compiles the clj files on the command line.
  
## Project development

If you want only library support in the form of `Clojure.dll` and supporting files, say as dependency for `C#`/`F#` project, you can just download the `Nuget` package for `Clojure`. [https://www.nuget.org/packages/Clojure/]. `Clojure.dll` and related are targeted for netstandard2.0 and netstandard2.1 and so should run on .Net Framework 4.6.1 and above, .Net Core 3.1, .Net 5.0, and .Net 6.0.  

(Unlike past distributions before 1.10, this package no longer has `Clojure.Main.exe` and `Clojure.Compile.exe` in a tools subdirectory that you have to move around. See above for getting a REPL.)