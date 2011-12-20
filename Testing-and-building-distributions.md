Most of the tests that ship with Clojure(JVM) run. Those that don’t make sense on ClojureCLR have been edited out.

There are two ways to run the Clojure test suite, by hand and by command.

## By hand

1. Get a REPL by starting Clojure.Main.
2. Execute (load "clojure/run_tests_i") and stand back.

## By command

1. Bring up a Visual Studio Command Prompt Window. 
2. Change directory to the root directory for the ClojureCLR solution. 
3. Execute

      `MSBuild.exe build.proj /target:Test /p:Configuration="Debug 3.5" /p:Platform="Any CPU"`
      

The configuration can be any of

* “Debug 3.5”
* “Release 3.5”
* “Debug 4.0”
* “Release 4.0”

In addition to testing, other `/target:` values can be specified:

* `Build` — just build the designated configuration
* `Test` — build and run the clojure test suite. This includes compiling various genclass and protocols needed for the testing.
* `Dist` — build and copy to the `dist\` folder the necessary files to run ClojureCLR (not including the test_clojure files)
