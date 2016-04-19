[[Previous Section|User Guide - Troubleshooting]]

# Known Issues

### Dependency Injection of Non-Static Inner Classes

As described in http://bugs.sun.com/view_bug.do?bug_id=5087240, the constructor metadata used for dependency injection may contain inconsistent information about parameter types for non-static inner classes.

Fluid Tools implements an algorithm to detect and handle such inconsistencies with assumptions that are highly likely to apply to any other VM with similar bugs but as of this writing, we have only been able to test that algorithm in Apple/Sun/Oracle VMs for Java 5, 6, and 7. However, since the use of non-static inner classes as components is rather rare, this bug should _very rarely_ have any effect on your use of Fluid Tools.

The algorithm is available as a replacement for direct reflection of constructor parameters and annotations and can be used as the following simple code snippet shows:

```java
final Constructor<?> constructor = …;

final Generics.Parameters parameters = Generics.describe(constructor);

for (int i = 0, count = parameters.size(); i < count; ++i) {
    final Type type = parameters.genericType(i);
    final Annotations[] annotations = parameters.annotations(i);
    …
}
```

In VMs where this algorithm turns out to be broken, dependency injection of non-static inner classes will throw an `IllegalStateException` with information about the VM. If you send that information back to us, we may be able to fix the problem with a minor release.
