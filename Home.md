ClojureCLR is a native implementation of Clojure targeting on .Net.

The main executables (REPLs) target:

* .Net Framework 4.6.1 and later
* .Net Core 3.1
* .Net 5.0

The ClojureCLR library for inclusion in other projects targets

* .Net Standard 2.0
* .Net Standard 2.1

ClojureCLR aims to be a feature-complete port of Clojure.  Its development closely tracks progress in the Clojure(JVM) project.  Many commits map directly to commits in the Clojure repo.  Our versioning also mirrors that of Clojure, so it should be easy to track our progress.   We aim to be behind Clojure releases by no more than four to eight weeks.  (Though there have been exceptions.  Sorry.)

## Discussion, bugs, etc.

* [ClojureCLR Google group](https://groups.google.com/g/clojure-clr):   Questions, comments, suggestions, etc., specifically related to ClojureCLR.  The regular [Clojure group](https://groups.google.com/g/clojure) and [ClojureScript group](https://groups.google.com/g/clojurescript) are useful for general Clojure(Script) usage questions.
* [Gitter CLR chat room](https://gitter.im/clojure-clr/community): another forum for discussion.
* [Bug reports](https://clojure.atlassian.net/jira/software/c/projects/CLJCLR/issues). Bug reports, requests for enhancements, etc. should be posted here.

General Clojure documentation is available at [clojure.org](https://clojure.org/).  ClojureCLR-specific information is found in this wiki.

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