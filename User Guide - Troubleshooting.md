[[Previous Section|User Guide - Applications]]

# Troubleshooting #
You can get away with a lack of understanding about how something works as long as it works as expected. In any other case? You need information.

The only multi-step functionality in Fluid Tools is dependency injection, therefore we will only discuss in this section potential issues related to that. Issues with all other functionality are relatively easy to inspect and fix and if all else fails, you can always inspect the [source code](https://github.com/aqueance/fluid-tools).

In developing Fluid Tools, we follow the "fail fast" principle; that is, error situations should be recognized as early as possible, namely as compilation or build errors. Assuming useful error messages are presented, such cases should also be relatively easy to inspect and fix, thus compilation and build errors should not warrant a long winded discussion.

What do warrant longer discussion are run-time errors.

## Dependency Injection Mechanism ##
Dependency injection in Fluid Tools is a relatively simple matter. At its heart is a mechanism inspired by the [service provider](http://docs.oracle.com/javase/6/docs/technotes/guides/jar/jar.html#Service%20Provider) concept: a text file with names of classes, generated automatically at build time and consumed at run time.

### Build Time ###
As part of the _build_ process, the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] scans the just compiled classes to find `@Component` annotated classes, and classes that either are annotated with `@ComponentGroup`, or extend a class or implement an interface that is.

For each Java package where such classes have been found, a class is generated that implements `PackageBindings` with code to register in a dependency injection container each class from the corresponding package.

The names of these generated classes, and the ones created manually, if any, are then collected in a service provider file for the `PackageBindings` interface. That service provider file and the generated classes are then packaged by Maven into the final project artifact along with the compiled classes.

The names of all classes annotated with `@ServiceProvider`, and those that extend a class or implement an interface that is, are also collected in a suitable service provider file and packaged into the project artifact.

### Run Time ###
At _run time_, when a dependency injection container is first accessed, Fluid Tools loads from the affected class loader and its ancestry, if not already populated, the `PackageBinding` service provider files generated during the build and populates a dependency injection container hierarchy with the components registered by the bindings classes contained therein.

Based on the now populated container, the original request to the dependency injection container is served and control returns to the caller.

### Potential Issues ###
Dependency injection related potential issues are, more or less, as follows:
  1. exception about missing dependency when instantiating a component,
  1. missing component from a [[component group|User Guide - Overview#overview_component-groups]],
  1. missing [[service provider|User Guide - Overview#overview_service-providers]],
  1. exception about duplicate bindings when a dependency injection container is populated,
  1. exception about multiple constructors when instantiating a component,
  1. wrong component instance being injected.

In light of the component discovery delineated [[above|User Guide - Troubleshooting#troubleshooting_dependency-injection-mechanism]], there are only so many things that can go wrong:
  * missing `@Component`, `@ComponentGroup`, or `@ServiceProvider` annotation (issue 1, 2, 3, 6),
  * missing Maven project configuration to invoke the composition plugin (issue 1, 2, 3, 6),
  * missing dependency on the Maven artifact that contains some required component (issue 1, 2, 3, 6),
  * multiple dependencies on Maven artifacts that contain a component bound to a given interface (issue 4),
  * missing `primary = false` from the `@Component` annotation (issue 4)
  * missing `@Optional` or `@ComponentGroup` annotation on a field or constructor parameter (issue 1, 2),
  * component class is not visible to the class loader you are using (issue 1, 2, 3),
  * missing `@Inject` annotation on a constructor, field, or method (issue 5),
  * missing context annotation or type parameter (issue 6).
  * missing `stateful = true` from the `@Component` annotation (issue 6)
  * `automatic = false` at the `@Component` annotation without manual or factory based registration of the component in question (issue 1)

In the following sections, rather than discussing each problem separately, we are going to analyze the log messages produced during the build and when a dependency injection container is populated so as to give you the necessary information to successfully diagnose and fix the root cause of the particular issue you are facing.

In the next sections, we will use the final version of the Hello World application shown in the [Getting Started Guide](GettingStarted.md) to produce a sample build log and startup log and dissect, with the lines numbers added for later reference.

After presenting the build and start-up logs, we will correlate the two and give a few examples on how you could use them to diagnose some particular dependency injection related run-time problems.

## Build Log ##
To get information as to what Fluid Tools does during the build, invoke Maven with the `-Dfluidity.maven.verbose` option:
```
[tutorial/hello-world] $ mvn clean package -Dlogging -Dverbose -Dfluidity.maven.verbose
```

The resulting log, trimmed and slightly edited for clarity, consists of the following parts, with short explanations given when due:
  * Root project, which is just an aggregate and builds no artifact:
```
 1: [INFO] ------------------------------------------------------------------------
 2: [INFO] Building Hello World 1.0-SNAPSHOT
 3: [INFO] ------------------------------------------------------------------------
```
  * The I/O component interface module, which consists only of a Java interface and so no Fluid Tools plugin is invoked:
```
 4: [INFO]
 5: [INFO] ------------------------------------------------------------------------
 6: [INFO] Building Simple Output API 1.0-SNAPSHOT
 7: [INFO] ------------------------------------------------------------------------
…
 8: [INFO] --- maven-jar-plugin:2.3.2:jar (default-jar) @ simple-output-api ---
 9: [INFO] Building jar: simple-output-api/target/simple-output-api-1.0-SNAPSHOT.jar
```
  * The default implementation of the I/O component interface:
```
10: [INFO] ------------------------------------------------------------------------
11: [INFO] Building Simple Output Default Implementation 1.0-SNAPSHOT
12: [INFO] ------------------------------------------------------------------------
…
13: [INFO] --- composition-maven-plugin:1.0:process-annotations (default) @ simple-output-default-impl ---
14: [INFO] Service provider descriptor META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings contains:
15: [INFO]   tutorial.PackageBindings$SimpleOutputDefaultImpl (generated)
16: [INFO] Class tutorial.PackageBindings$SimpleOutputDefaultImpl registers:
17: [INFO]   Components:
18: [INFO]     tutorial.SimpleOutputImpl
…
19: [INFO] --- maven-jar-plugin:2.3.2:jar (default-jar) @ simple-output-default-impl ---
20: [INFO] Building jar: simple-output-default-impl/target/simple-output-default-impl-1.0-SNAPSHOT.jar
```
    * Note **line 13** introducing the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]], and its output:
      * the name of a service provider descriptor file in **line 14**, followed by
      * the class names it contains in **line 15**, followed by
      * the component implementation class that will be registered at run time in **line 18**.
  * The application implementation:
```
21: [INFO] ------------------------------------------------------------------------
22: [INFO] Building Hello World Implementation 1.0-SNAPSHOT
23: [INFO] ------------------------------------------------------------------------
…
24: [INFO] --- composition-maven-plugin:1.0:process-annotations (default) @ hello-world-impl ---
25: [INFO] Service provider descriptor META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings contains:
26: [INFO]   tutorial.PackageBindings$HelloWorldImpl (generated)
27: [INFO] Class tutorial.PackageBindings$HelloWorldImpl registers:
28: [INFO]   Components:
29: [INFO]     tutorial.HelloWorld
…
30: [INFO] --- maven-jar-plugin:2.3.2:jar (default-jar) @ hello-world-impl ---
31: [INFO] Building jar: hello-world-impl/target/hello-world-impl-1.0-SNAPSHOT.jar
```
    * Note **line 24** introducing the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]], and its output:
      * the name of a service provider descriptor file in **line 25**, followed by
      * the class names it contains in **line 26**, followed by
      * the component implementation class that will be registered at run time in **line 29**.
  * The logging framework based implementation of the I/O component interface:
```
32: [INFO] ------------------------------------------------------------------------
33: [INFO] Building Simple Output Logging Implementation 1.0-SNAPSHOT
34: [INFO] ------------------------------------------------------------------------
…
35: [INFO] --- composition-maven-plugin:1.0:process-annotations (default) @ simple-output-logging-impl ---
36: [INFO] Service provider descriptor META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings contains:
37: [INFO]   tutorial.PackageBindings$SimpleOutputLoggingImpl (generated)
38: [INFO] Class tutorial.PackageBindings$SimpleOutputLoggingImpl registers:
39: [INFO]   Components:
40: [INFO]     tutorial.SimpleLoggingImpl
…
41: [INFO] --- maven-jar-plugin:2.3.2:jar (default-jar) @ simple-output-logging-impl ---
42: [INFO] Building jar: simple-output-logging-impl/target/simple-output-logging-impl-1.0-SNAPSHOT.jar
```
    * Note **line 35** introducing the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]], and its output:
      * the name of a service provider descriptor file in **line 36**, followed by
      * the class names it contains in **line 37**, followed by
      * the component implementation class that will be registered at run time in **line 40**.
  * The application wrapper:
```
43: [INFO] ------------------------------------------------------------------------
44: [INFO] Building Hello World Application 1.0-SNAPSHOT
45: [INFO] ------------------------------------------------------------------------
…
46: [INFO] --- maven-jar-plugin:2.3.2:jar (default-jar) @ hello-world-app ---
47: [WARNING] JAR will be empty - no content was marked for inclusion!
48: [INFO] Building jar: hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
…
49: [INFO] --- standalone-jar-maven-plugin:1.0:standalone (default) @ hello-world-app ---
50: [INFO] Manifest handler file:jar-manifest-command-launcher-impl-1.0.jar
51: [INFO] Main class: built in
52: [INFO] Dependency archives:
53: [INFO]   logging-commons-impl-1.0.jar
54: [INFO]   simple-output-api-1.0-SNAPSHOT.jar
55: [INFO]   cli-bootstrap-spi-1.0.jar
56: [INFO]   hello-world-app-1.0-SNAPSHOT.jar
57: [INFO]   commons-logging-1.1.1.jar
58: [INFO]   foundation-api-1.0.jar
59: [INFO]   composition-container-support-1.0.jar
60: [INFO]   hello-world-impl-1.0-SNAPSHOT.jar
61: [INFO]   composition-container-spi-1.0.jar
62: [INFO]   composition-api-1.0.jar
63: [INFO]   composition-impl-1.0.jar
64: [INFO]   composition-command-line-impl-1.0.jar
65: [INFO]   cli-bootstrap-1.0.jar
66: [INFO]   composition-container-simple-impl-1.0.jar
67: [INFO]   composition-container-support-impl-1.0.jar
68: [INFO]   simple-output-logging-impl-1.0-SNAPSHOT.jar
69: [INFO]   composition-bootstrap-support-1.0.jar
70: [INFO]   foundation-impl-1.0.jar
71: [INFO] Unpacked archives:
72: [INFO]   foundation-utils-1.0.jar
73: [INFO] Replacing jar: hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
```
    * Note **line 49** introducing the [[standalone archive plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]], and its output:
      * the [[manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]] configured for the project in **line 50**,
      * the main class, which in this case is provided by Fluid Tools, in **line 51**,
      * the list of archives packaged into the application archive in **lines 53-70**, including those that were produced above:
        * the I/O component interface in **line 54**,
        * the logging framework based implementation of the I/O component interface in **line 68**, with
          * the logging framework adapter for Apache commons-logging in **line 53**, and
          * Apache commons-logging itself in **line 57**,
        * the application implementation in **line 60**, and
        * the original project artifact in **line 56** that is replaced, as **line 73** shows, by the self-containing application archive,
      * and the archive, in **line 72**, whose content will be directly available to the Java launcher in the application archive to bootstrap the application.

## Startup Log ##
When a dependency injection container is populated, detailed log messages are emitted at debug level about what is happening.

To produce the start-up logs, the sample application is started with debug logs enabled:
```
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -Dorg.apache.commons.logging.simplelog.defaultlog=debug\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
```

The resulting debug log messages are broken down to the following ranges, slightly edited and with line numbers added for clarity. When its due, short explanations are given to highlight some useful characteristics of some of the log messages.

The main reason we list and analyze these log messages is so that you can correlate what you see in your case with the example discussed herein and thus identify what is happening in _your_ case.

The start-up log with brief highlights is as follows.
  * Discovery of `PackageBindings` service provider files.
```
 1: [DEBUG] ContainerBootstrapImpl - Created new container 72e6f7d2 for class loader org.fluidity.foundation.jarjar.URLClassLoader@6d4c1103
 2: [DEBUG] ClassDiscoveryImpl - Loading 'bindings' type service provider files for interface org.fluidity.composition.spi.PackageBindings using class loader org.fluidity.foundation.jarjar.URLClassLoader@6d4c1103
 3: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/logging-commons-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
 4: [DEBUG] ClassDiscoveryImpl - Found class org.fluidity.foundation.impl.PackageBindings$LoggingCommonsImpl
 5: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/hello-world-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
 6: [DEBUG] ClassDiscoveryImpl - Found class tutorial.PackageBindings$HelloWorldImpl
 7: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/composition-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
 8: [DEBUG] ClassDiscoveryImpl - Found class org.fluidity.composition.PackageBindings$CompositionImpl
 9: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/composition-command-line-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
10: [DEBUG] ClassDiscoveryImpl - Found class org.fluidity.composition.cli.impl.PackageBindings$CompositionCommandLineImpl
11: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/simple-output-logging-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
12: [DEBUG] ClassDiscoveryImpl - Found class tutorial.PackageBindings$SimpleOutputLoggingImpl
13: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/composition-bootstrap-support-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
14: [DEBUG] ClassDiscoveryImpl - Found class org.fluidity.composition.spi.PackageBindings$CompositionBootstrapSupport
15: [DEBUG] ClassDiscoveryImpl - Loading jarjar:file:hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar!:/META-INF/dependencies/foundation-impl-1.0.jar!:/META-INF/services/bindings/org.fluidity.composition.spi.PackageBindings
16: [DEBUG] ClassDiscoveryImpl - Found class org.fluidity.foundation.PackageBindings$FoundationImpl
```
    * In **line 1**, the container being populated is identified with its system hash code, `72e6f7d2`. Subsequent references to the container will use the same identifier. This line also identifies the class loader associated with the populated container.
    * **Line 2** identifies as "`bindings`" the service provider type (a variation on the [service provider](http://docs.oracle.com/javase/6/docs/technotes/guides/jar/jar.html#Service%20Provider) concept) to discover.
    * The **odd lines from 3 to 15** identify the service provider files that have been discovered.
      * Note the `jarjar:` URLs that point to resources in [[nested archives|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives]] within the application archive.
      * Note also that only two of the discovered bindings come from the sample application; the rest is part of Fluid Tools.
    * The **even lines from 4 to 16** identify the `PackageBindings` class names found therein, which in this particular case happens to be one per service provider file.
    * Any invocation of service provider discovery using `ServiceProviders` should result in a list of lines similar to **lines 2 to 16**.
  * Processing the `PackageBindings` components, with actual component bindings listed for each, to populate the original container, `72e6f7d2`:
```
17: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding org.fluidity.composition.container.impl.ClassDiscoveryImpl@281acd47 to interface org.fluidity.foundation.ClassDiscovery (primary)
18: [DEBUG] ContainerBootstrapImpl - Processing org.fluidity.foundation.impl.PackageBindings$LoggingCommonsImpl in container 72e6f7d2
19: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.foundation.impl.CommonsLogFactory to interface org.fluidity.foundation.spi.LogFactory (stateless, primary)
20: [DEBUG] ContainerBootstrapImpl - Processing tutorial.PackageBindings$HelloWorldImpl in container 72e6f7d2
21: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class tutorial.HelloWorld to interface org.fluidity.deployment.cli.Application (stateless, primary)
22: [DEBUG] ContainerBootstrapImpl - Processing org.fluidity.composition.PackageBindings$CompositionImpl in container 72e6f7d2
23: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.composition.DeferredReferenceInterceptor to class org.fluidity.composition.DeferredReferenceInterceptor group [org.fluidity.composition.spi.ComponentInterceptor] (stateless, primary)
24: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.composition.LogComponentFactory to interface org.fluidity.foundation.Log (stateless, primary)
25: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.composition.DeferredReferenceFactory to interface org.fluidity.foundation.Deferred.Reference (stateless, primary)
26: [DEBUG] ContainerBootstrapImpl - Processing org.fluidity.composition.cli.impl.PackageBindings$CompositionCommandLineImpl in container 72e6f7d2
27: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.composition.cli.impl.RuntimeTermination to interface org.fluidity.composition.spi.ContainerTermination (stateless, primary)
28: [DEBUG] ContainerBootstrapImpl - Processing tutorial.PackageBindings$SimpleOutputLoggingImpl in container 72e6f7d2
29: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class tutorial.SimpleLoggingImpl to interface tutorial.SimpleOutput (stateless, primary)
30: [DEBUG] ContainerBootstrapImpl - Processing org.fluidity.composition.spi.PackageBindings$CompositionBootstrapSupport in container 72e6f7d2
31: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.composition.spi.ContainerTerminationJobs to interface org.fluidity.composition.spi.ContainerTermination.Jobs (stateless, primary)
32: [DEBUG] ContainerBootstrapImpl - Processing org.fluidity.foundation.PackageBindings$FoundationImpl in container 72e6f7d2
33: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.foundation.StandardOutLogFactory to interface org.fluidity.foundation.spi.LogFactory (stateless, fallback)
34: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding class org.fluidity.foundation.ConfigurationImpl to interface org.fluidity.foundation.Configuration (stateless, primary)
35: [DEBUG] SimpleContainerImpl - container 72e6f7d2: binding org.fluidity.composition.ContainerLifecycle@5488e2dd to class org.fluidity.composition.ContainerLifecycle (primary)
```
    * **Line 21** binds the `HelloWorld` class from the sample application while **line 29** binds the `SimpleLoggingImpl` component from the sample application.
    * **Line 33** shows how binding a [[default component|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_default-implementation]] looks like, compared to its non-default counterpart in **line 19**:
      * Note that both components are bound to the same interface, `LogFactory`, but
      * one is bound as `primary` while the other as `fallback`.
  * Initialization of the container before control returns to the application:
```
36: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using org.fluidity.foundation.impl.CommonsLogFactory@203fa5ac
37: [DEBUG] SimpleContainerImpl - container 72e6f7d2 > 1ebcda2d: binding org.fluidity.foundation.impl.CommonsLogImpl@48067064 to interface org.fluidity.foundation.Log (primary)
38: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using org.fluidity.foundation.impl.CommonsLogImpl@48067064 for @Component.Reference(type=org.fluidity.foundation.Log@989080272<org.fluidity.composition.spi.ContainerTerminationJobs@254432682>)
39: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using org.fluidity.composition.spi.ContainerTerminationJobs@671ff436 for @Component.Reference(type=org.fluidity.composition.spi.ContainerTermination.Jobs@610145197<org.fluidity.composition.cli.impl.RuntimeTermination@1039630400>)
40: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using org.fluidity.composition.cli.impl.RuntimeTermination@313a53d
41: [DEBUG] ContainerBootstrapImpl - Initializing container 72e6f7d2
```
    * Here, **line 36** shows which of the `LogFactory` components was chosen and used in **line 37** to produce a `Log` component instance to inject to some component at **line 38**.
    * **Line 37** shows how use of a child container appears in the log: "`container 72e6f7d2 > 1ebcda2d`"
    * **Line 38** shows how context annotations are printed.
      * Note that full parameterized types are printed with system hash codes that identify not instances but classes.
    * **Line 41** is there only to isolate log messages by calls to custom `PackageBindings.initialize(…)` methods from the previous messages in case one throws an exception.
  * Command line application bootstrap:
```
42: [DEBUG] SimpleContainerImpl - container 72e6f7d2 > 716925b0: binding class org.fluidity.deployment.launcher.ShellApplicationBootstrap to class org.fluidity.deployment.launcher.ShellApplicationBootstrap (stateless, primary)
43: [DEBUG] SimpleContainerImpl - container 72e6f7d2 > 5f326484: binding org.fluidity.foundation.impl.CommonsLogImpl@7471dc3d to interface org.fluidity.foundation.Log (primary)
44: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using org.fluidity.foundation.impl.CommonsLogImpl@7471dc3d for @Component.Reference(type=org.fluidity.foundation.Log@989080272<tutorial.SimpleLoggingImpl@295726648>)
45: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using tutorial.SimpleLoggingImpl@5c1428ea
46: [DEBUG] ComponentCacheImpl - container 72e6f7d2: using tutorial.HelloWorld@2f8a49e0
47: [DEBUG] ComponentCacheImpl - container 72e6f7d2 > 716925b0: using org.fluidity.deployment.launcher.ShellApplicationBootstrap@1ff82982
```
    * Here, **line 46** shows instantiation of the `HelloWorld` class, preceded by
    * **line 45** showing the instantiation of its dependency, `SimpleLoggingImpl`, preceded by
    * **lines 43-44** showing the instantiation of its `Log` dependency.
    * The identifiers after the `@` sign in the component logs are system hash codes that identify the particular component instance and can be used to correlate with other log messages related to the same component.
  * Application running:
```
48: [INFO] SimpleLoggingImpl - Hello World!
```
  * Application terminating:
```
49: [DEBUG] ContainerBootstrapImpl - container 72e6f7d2 shut down
```

## Correlating the Logs ##
As you may recall from the [Getting Started Guide](GettingStarted.md), the final application defined an application class, `HelloWorld`, an I/O component interface that it depends on, `SimpleOutput`, and two implementations thereof, `SimpleOutputImpl` and `SimpleLoggingImpl`. The latter also used a component interface from Fluid Tools, `Log`, and when the application was built to produce the [[build log|User Guide - Troubleshooting#troubleshooting_dependency-injection-mechanism_build-time]], it was configured to use the Apache commons logging framework adapter implementation of the `Log` interface.

In this section we will focus on these in the build and start-up logs and show how the pieces fit and the information is best viewed with three copies of this document open at the same time:
  * one copy showing this section,
  * a second copy showing the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]], and
  * a third copy showing the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]],

As mentioned in the [[Dependency Injection Mechanism|User Guide - Troubleshooting#troubleshooting_dependency-injection-mechanism]] section, the connection between the build-time and run-time activities is a list of service provider files embedded in Java archives.

The service provider interface is `org.fluidity.composition.spi.PackageBindings` and the correlation goes as follows:
  1. The provider files for the sample application are generated by the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] in **lines 13-18**, **25-29**, and **35-40** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]], and
    * placed in the respective Java archives in **lines 20**, **31**, and **42** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]].
  1. When the application is assembled, two of these are packaged inside the application archive in **lines 60** and **68** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]].
  1. The dependency injection container bootstrap logic then asks a suitable class loader for the service provider files in **line 2**, and discovers seven such files in **lines 3-16**, of the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]];
    * among those found, the two files packaged in the application archive in **lines 60** and **68** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]] are loaded in **lines 5-6** and **11-12** of the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]], respectively.
  1. As the loaded bindings are processed:
    * **line 21** of the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]] shows registration of `HelloWorld` found during the build and listed in **line 29** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]],
    * **line 29** of the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]] shows registration of `SimpleLoggingImpl` found during the build and listed in **line 40** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]],
    * **line 24** of the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]] shows registration of a [[component factory|User Guide - Overview#overview_component-factories]] for the `Log` component.
  1. Once the dependency injection container has been initialized, the application bootstrap begins as reflected in the [[startup log|User Guide - Troubleshooting#troubleshooting_startup-log]]:
    * **line 42** shows registration of the main class that has been reported in **line 51** of the [[build log|User Guide - Troubleshooting#troubleshooting_build-log]];
    * **line 43** and **line 44** show registration and instantiation, respectively, of the `Log` component by its factory,
    * **line 45** shows instantiation of the `SimpleLoggingImpl` component with its `Log` dependency resolved with the component from **line 44**,
    * **line 46** shows instantiation of the `HelloWorld` component with its `SimpleOutput` dependency resolved with the component from **line 45**, and
    * **line 47** shows instantiation of the main class with its `Application` dependency resolved with the component from **line 46**.

## Usage Examples ##
In the following sections, we will look at examples of errors and describe how you would go about resolving them based on the build and startup logs as described in the respective sections.

### Missing Dependency ###
Let us say that when you issue the command given in the [[Startup Log|User Guide - Troubleshooting#troubleshooting_startup-log]] section, you get the following exception, slightly edited for clarity and with nice, juicy stack traces in place of the ellipses:
```
Exception in thread "main" org.fluidity.composition.ComponentContainer$InstantiationException:
 [@Component.Reference(type=…) class org.fluidity.deployment.launcher.ShellApplicationBootstrap,
  @Component.Reference(type=…) interface org.fluidity.deployment.cli.Application]
…
Caused by: org.fluidity.composition.ComponentContainer$ResolutionException:
 Dependency interface tutorial.SimpleOutput of class tutorial.HelloWorld cannot be satisfied
…
```

First, let us see what the exception actually says: there was an exception when trying to _resolve_ the `SimpleOutput` dependency of `HelloWorld` and, as a result, there was an exception when _instantiating_ a component to satisfy the `Application` dependency of `ShellApplicationBootstrap`.

In other words, the problem is that no component is _bound_ to the `SimpleOutput` component interface.

What do we do?
  1. We run the application with debug logs enabled as shown in the [[Startup Log|User Guide - Troubleshooting#troubleshooting_startup-log]] section, start looking through the startup log and find that, indeed, _nothing_ is bound to the `SimpleOutput` interface.
  1. Next thing to do is to find out what component class _should_ have been bound. We find that we have two potential implementations, `SimpleOutputImpl` and `SimpleLoggingImpl` from the `simple-output-default-impl` and `simple-output-logging-impl` modules, respectively.
  1. Having that figured out, we look again through the startup log to see if a `PackageBindings` implementation has been discovered in any of those archives only to find that no, _none_ of them can be found mentioned among the loaded `PackageBindings` classes.
  1. How can that be? The first thing to check is whether the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] has been configured for the Maven project. In order to see what is going on during the build, we make a new build with debug logging enabled for the Fluid Tools plugins as shown in the [[Build Log|User Guide - Troubleshooting#troubleshooting_build-log]] section.
  1. The next thing to inspect in the build log is the output of the [[standalone archive plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] to see which of the two possible Java archives, `simple-output-default-impl-*.jar` and `simple-output-logging-impl-*.jar`, it packages into the application archive.
  1. Having found `simple-output-logging-impl-1.0-SNAPSHOT.jar` to be packaged into the application archive, we then check the output of the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] for the corresponding Maven module, if it can at all be found.
  1. Having the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] invoked for the `simple-output-logging-impl` module, we conclude that there must be something wrong with the `@Component` annotation of the `SimpleOutput` component implementation in that module.
  1. Inspecting the `SimpleLoggingImpl` class we find that, indeed, it does not have a `@Component` annotation present at all.
  1. Adding the `@Component` annotation to the `SimpleLoggingImpl` class and making a new build, the application now executes without error and it prints `Hello World!` as it should.
  1. And with that we have resolved the instantiation error caused by a failure to resolve a `SimpleOutput` dependency.
  1. Since any mistake made once may have been made again, we check the other implementation of `SimpleOutput` for a missing `@Component` annotation, just for good measure.

### Multiple Component Implementations ###
Let us say that when you issue the command given in the [[Startup Log|User Guide - Troubleshooting#troubleshooting_startup-log]] section, you get the following exception, slightly edited for clarity and with a long stack trace in place of the ellipsis:
```
Exception in thread "main" org.fluidity.composition.ComponentContainer$BindingException:
 Component interface tutorial.SimpleOutput bound twice: tutorial.SimpleLoggingImpl and tutorial.SimpleOutputImpl
 …
```

The error message could not be clearer: there are two component classes, `SimpleLoggingImpl` and `SimpleOutputImpl`, bound to the same component interface, `SimpleOutput`.

How can that be?
  1. We run the application with debug logs enabled as shown in the [[Startup Log|User Guide - Troubleshooting#troubleshooting_startup-log]] section, start looking through the startup log and find that, indeed, both classes are bound, each by a `PackageBindings` class coming from `simple-output-logging-impl-1.0.0-SNAPSHOT.jar` and `simple-output-default-impl-1.0.0-SNAPSHOT.jar`, respectively.
  1. That indicates that, for some reason, both Java archives are packaged into the application archive even though we intended to have only one packaged at any time. In order to see what is going on during the build, we make a new build with debug logging enabled for the Fluid Tools plugins as shown in the [[Build Log|User Guide - Troubleshooting#troubleshooting_build-log]] section.
  1. Inspecting the output of the [[standalone archive plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] in the build log, we see that, indeed, both of these archives, `simple-output-default-impl-*.jar` and `simple-output-logging-impl-*.jar`, are packaged into the application archive.
  1. We remember that we created two Maven profiles to choose between the two archives and configured the profiles such that only one is active at any given time. Inspecting the Maven POM for the respective project, `hello-world-app`, we find that there is a typo in the profile configuration that enables _both_ of them when the `-Dlogging` parameter is specified in the Maven command line.
  1. Fixing that typo results in a correct build and the application now executes without error, printing `Hello World!` as it should.
  1. And with that we have resolved the binding error we set out to investigate.
  1. Since any mistake made once may have been made again, we check the other profile in the `hello-world-app` Maven project for correctness, just for good measure.

[[Next Section|User Guide - Known-Issues]]
