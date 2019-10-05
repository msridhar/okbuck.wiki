## Compiling on JDK 8

Error Prone on JDK 8 requires compiling with the custom [Error Prone javac compiler](https://search.maven.org/artifact/com.google.errorprone/javac/9%2B181-r4173-1/jar).  To use this compiler with Buck, follow these steps:

1. Download [javac-9+181-r4173-1.jar](https://repo1.maven.org/maven2/com/google/errorprone/javac/9+181-r4173-1/javac-9+181-r4173-1.jar).
2. Run `tooling/errorprone/createtinyjavaxtools.sh` to create a `tinyjavaxtools.jar` that contains key classes that need to be in Buck's bootclasspath.  Usage:
```
    createtinyjavaxtools.sh path/to/javac-9+181-r4173-1.jar
```
This creates `tinyjavaxtools.jar` in the directory from which it is run.

3. TODO


