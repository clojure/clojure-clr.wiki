For development work, you will need:

* .Net 4.0
* Visual Studio 2010  (Express edition not supported)
* [NuGet](http://nuget.org) installed in VS for package management

## Steps

* Check out the repo from the ClojureCLR Github site -- https://github.com/clojure/clojure-clr -- or, better yet, fork the project  and go from there.
* Download a zip of the DLR 1.0 DLLs.  Download [libs2.zip](http://sourceforge.net/projects/clojureclr/files/lib2.zip/download) from [the SourceForge project](https://sourceforge.net/projects/clojureclr/files/) where we now keep ClojureCLR downloads  and put in the `lib\` subdirectory of the project. 
* Use the NuGet package manager to install NUnit into the CSharp.Tests project.

## Tips

* Build products are placed in the bin\ subdirectory. We support Debug and Release builds for .NET 3.5 and 4.0.
* Make Clojure.Main your startup project.
* If you want to run the compiler (Clojure.Compile) under the debugger, find the post-compile step on the Clojure.Compile project and copy the list of files there to the command-line args for debugging if you want to debug compiling the core .clj files.
* The Clojure compiler looks for the Clojure libraries in either a) the current directory, b) the GAC, or c) another directory specified by the environment variable CLOJURE_LOAD_PATH. If your libraries aren't in one of these three places, it will balk.