ClojureCLR is a native implementation of Clojure on Microsoft’s .Net Framework, programmed in C# and using Microsoft's Dynamic Language Runtime (DLR).

See the [Clojure web site](http://www.clojure.org) for more information on Clojure.

## Goals

* Implement a feature-complete Clojure on top of CLR/DLR.
* Stay as close as possible to the JVM implementation.
* Spawn a cottage industry of people making Visual Studio extensions for Clojure, porting clojure-contrib libraries, etc.
 
## Status

ClojureCLR development closely tracks progress in the ClojureJVM project.  We index many of our commits directly to commits in  the Clojure repo, so it should be easy to track our progress. We try to be within a week or so of development milestones on the main Clojure project. 

## Wiki pages

### Getting started

* [Download binaries and start a REPL](wiki: Getting binaries)
* [Getting started developing ClojureCLR](Getting source) 
    * [Testing and building distributions](Testing and building distributions)

### CLR Interop

* [Basic CLR interop](Basic-CLR-interop)
* [_ByRef_ and `params` parameters](ByRef-and-params)
* [Working with enums](Working-with-enums)
* [Loading assemblies](Loading-assemblies)
* [Specifying types](Specifying-types)
* [Calling generic methods](Calling-generic-methods)
* [Defining types](Defining-types)




## License

The use and distribution terms for this software are covered by the [Eclipse Public License 1.0](http://eclipse.org/legal/epl-v10.html). For downloads with binaries of the DLR, other licenses will apply. The exact license depends on the version of the DLR. Inspect the download for details.