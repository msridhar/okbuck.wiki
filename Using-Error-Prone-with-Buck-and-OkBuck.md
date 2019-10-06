## Using Error Prone javac on JDK 8

Using Error Prone on JDK 8 requires compiling with the [Error Prone javac compiler](https://search.maven.org/artifact/com.google.errorprone/javac/9%2B181-r4173-1/jar).  (If you are on JDK 11 you don't need to follow these steps.)  To use this compiler with Buck, follow these steps:

1. Download [javac-9+181-r4173-1.jar](https://repo1.maven.org/maven2/com/google/errorprone/javac/9+181-r4173-1/javac-9+181-r4173-1.jar).
2. Run `tooling/errorprone/createtinyjavaxtools.sh` to create a `tinyjavaxtools.jar` that contains key classes that need to be in Buck's bootclasspath.  Usage:
```
    createtinyjavaxtools.sh path/to/javac-9+181-r4173-1.jar
```
This creates `tinyjavaxtools.jar` in the directory from which it is run.

3. Add the following to your `.buckconfig` file to use the Error Prone javac:
```
[tools]
  javac_jar = path/to/javac-9+181-r4173-1.jar
```

4. Add `-Xbootclasspath/p:path/to/tinyjavaxtools.jar` to your `.buckjavaargs` file to place `tinyjavaxtools.jar` in the Buck bootclasspath.

Once you complete these steps, Buck Java builds will compile with the Error Prone javac, and you are ready to enable Error Prone.


