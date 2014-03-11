ClojureCLR is a native implementation of Clojure on Microsoft’s .Net Framework, programmed in C# and using Microsoft's Dynamic Language Runtime (DLR).

See the [Clojure web site](http://www.clojure.org) for more information on Clojure.

## Goals

* Implement a feature-complete Clojure on top of CLR/DLR.
* Stay as close as possible to the JVM implementation.
 
## Status

ClojureCLR development closely tracks progress in the ClojureJVM project.  We index many of our commits directly to commits in  the Clojure repo, so it should be easy to track our progress. We try to be within a week or so of development milestones on the main Clojure project. 

## Discussion, bugs, etc.

The ClojureCLR mailing list at https://groups.google.com/forum/#!forum/clojure-clr can be used for questions, comments, suggestions, etc., specifically related to ClojureCLR.  (The regular Clojure forum can be used for generic Clojure and ClojureJVM-specific questions.)

Bugs, requests for enhancements and similar can be posted at http://dev.clojure.org/jira/browse/CLJCLR .

## Wiki pages

### Getting started

* [Download binaries and start a REPL](wiki/Getting-binaries)
* [Using ClojureCLR in a C# project](wiki/Using-ClojureCLR-in-a-C%23-project)
* [Developing ClojureCLR](wiki/Developing-ClojureCLR)


### CLR Interop

* [Basic CLR interop](wiki/Basic-CLR-interop)
* [_ByRef_ and `params` parameters](wiki/ByRef-and-params)
* [Working with enums](wiki/Working-with-enums)
* [Loading assemblies](wiki/Loading-assemblies)
* [Specifying types](wiki/Specifying-types)
* [Calling generic methods](wiki/Calling-generic-methods)
* [Defining types](wiki/Defining-types)




## License

The use and distribution terms for this software are covered by the [Eclipse Public License 1.0](http://eclipse.org/legal/epl-v10.html). For downloads with binaries of the DLR, other licenses will apply. The exact license depends on the version of the DLR. Inspect the download for details.