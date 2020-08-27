As a modern program, LibertyBans takes advantage of the newer APIs introduced in Java 11. It will not run on Java 8; it *cannot* run on Java 8. The many new tools available to developers in newer Java versions allow creating faster, higher-quality programs with less code. There are also known bugs in Java 8 itself!

## Enhancements

A lot has changed since Java 8. Here is just a snapshot of the changes from 8 to 11:

* Jigsaw modularisation
* CompletableFuture enhancements
* StackWalker API
* Low-level concurrency APIs as safe and supported alternatives to sun.misc.Unsafe
* Ahead of time compilation
* Prebuild minimized runtime images
* Compact strings
* IO-related constructors accept Charset instead of a String.
* try-with-resources improvements
* File IO additions
* var keyword
* HttpClient API
* Immutable collection factory methods
* Additions to streams
* Experimental JIT compiler from GraalVM
* Improvements to the G1 garbage collector, as well as more modern, state-of-the-art garbage collectors (ZGC and Shenandoah)
* TLS 1.3 support

Of the many performance improvements, hastening of reflection, more compact Strings, and improved hash structure performance are especially relevant for Minecraft servers.

Of these changes listed here, LibertyBans heavily relies on CompletableFuture improvements, makes frequent use of the StackWalker API, uses the more organised IO-related constructors and try-with-resources declarations, often depends on of the immutable collection factory methods, takes advantage of the HttpClient API, and uses the var keyword to further simplify programming.

## Bug Fixes

There are, in fact, many known bugs in Java 8, which have been fixed in newer versions.

* HashMap#computeIfAbsent https://bugs.openjdk.java.net/browse/JDK-8071667 . HashMap is one of the most commonly used Java classes!
* ConcurrentHashMap#computeIfAbsent https://bugs.openjdk.java.net/browse/JDK-8062841 . ConcurrentHashMap is also pretty widely used, designed for high concurrency and thread safety.
* MethodHandle https://mail.openjdk.java.net/pipermail/hotspot-dev/2018-February/030068.html . MethodHandle is rarer; it is a more efficient alternative to traditional reflection.



