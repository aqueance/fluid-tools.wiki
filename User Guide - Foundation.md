[[Previous Section|User Guide - Composition]]

# Fluid Tools Foundation #
The foundation components in Fluid Tools provide functionality from the mere useful to those sorely missing from the standard Java libraries. The next section discuss these functions in detail.

**Warning**: some code examples in these sections make use of closures; please read our [[introduction to closures|User Guide - Overview#overview_coding-practices_closures]] before inspecting these examples.

## Logging ##
Logging normally involves calling a static method on some logger factory to get a logger and stashing that logger in some static variable.

In addition to being simple and neat, there is just one nuisance with that solution: the violation of the [Dependency Inversion Principle](http://www.objectmentor.com/resources/articles/dip.pdf) by that hard-coded dependence on a class.

This may not sound much at first but little things add up. We still remember the joy of getting rid of the annoying warnings, all over the build, about missing logging configuration in test cases – just because some classes had hard-coded references to the logging framework used _in production_.

The problem becomes worse when developing libraries because you _don't_ want to dictate what logging framework clients of your library should use or bridge.

As a solution, Fluid Tools offers _dependency injected loggers_, which is the _recommended_ mechanism in [[Fluid Tools applications|User Guide - Applications]] to the old school logger acquisition logic outlined above.

Consider this component, with the `MyComponent` interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
import org.fluidity.composition.Component;
import org.fluidity.foundation.Log;

@Component
final class MyComponentImpl implements MyComponent {

    private final Log log;

    MyComponentImpl(final Log<MyComponentImpl> log, …) {
        this.log = log;
        …
    }

    …
}
```

At run time, the component will receive a logger from the application's logging provider set up as discussed in the [[Logging Alternatives|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_logging-alternatives]] section.

In unit tests, the test case can provide a log sink instead of a real logger:
```
import import org.fluidity.foundation.Log;
import import org.fluidity.foundation.NoLogFactory;

…
final Log<MyComponent> log = NoLogFactory.consume(MyComponent.class)
final MyComponent component = new MyComponentImpl(log, …);
…
```

The type parameter to the `Log` interface is mandatory and is used to _name_ the underlying logger; a feature offered by most logging frameworks to emit the logger's name along with all messages produced through that logger.

### Logging Frameworks ###
Fluid Tools comes with [[native support|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_logging-alternatives]] for the well known logging frameworks.

If your logging framework is not among those natively supported by Fluid Tools, the solution is relatively simple:

In essence, you need to implement two interfaces and package them into a Java archive using Maven and the [[Composition Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]]. The resulting Java archive can then be used just like any other logger implementation listed in the [[Logging Alternatives|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_logging-alternatives]] section.

See the Java documentation of the `org.fluidity.foundation.spi.LogFactory` interface for more details.

### Logging Levels ###
Before any log message is constructed and sent to the underlying logging framework, the `Log` components check the state of the respective logging level.

Each `Log` component queries from its underlying logger and caches the state of four log levels, `TRACE`, `DEBUG`, `INFO`, and `WARNING`, until _explicitly_ told to invalidate that cached state. When that happens, the next log message emitted through that `Log` component will trigger querying the log levels again from the underlying logging framework.

If the application does not support changing logging levels at run-time, then there is no need to ever tell the `Log` components to invalidate their caches and since actual messages are constructed from their component parts _just before_ passing them on to the underlying logging framework, this ensures that logging will have as little impact in application performance as possible.

If, however, the application needs to support changing logging levels are run-time, a mechanism is provided to invalidate the cached state of all `Log` components in the application at once.

That mechanism is the `LogLevels` utility. The following call notifies all `Log` components in the application that logging levels have been updated and that each will need to query their logging level state again the next time a log message is emitted through them.
```
import org.fluidity.foundation.spi.LogLevels;
…
LogLevels.updated();
```

#### Logging Levels and JMX ####
Since logging frameworks usually allow managing the logging levels through JMX, an optional feature is provided by Fluid Tools to trigger a call to the above method through JMX. The MBean's object name is `org.fluidity.management:type=LoggingMBean` and the operation to be invoked is `logLevelsUpdated()`.

## Configuration ##
Configuring your application normally involves some mechanism to read configuration properties to be either used directly by the configured components or supplied to them, in the form of key-value mappings or data objects populated therefrom.

Fluid Tools offers a dependency injected solution to the problem of supplying components with their configuration settings without addressing the mechanism that actually [[provides the properties|User Guide - Foundation#fluid-tools-foundation_configuration_property-provider]] underlying those settings.

### Component Settings ###
Components in Fluid Tools receive their settings in the form of a custom interface. Consider the following component as a starting point, using the `MyComponent` interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
final class MyComponentImpl implements MyComponent {

    private final int intProperty;
    …

    MyComponentImpl(final Settings settings) {
        this.intProperty = settings.intProperty();
        …
    }

    interface Settings {

        int intProperty();

        …
    }
}
```

If the component was `public`, its `Settings` interface could be implemented and injected to the `MyComponentImpl` component, but in a well designed system the component _class_ is not visible to anyone, unlike the component interface, which normally is.

In cases when these settings apply to all possible implementations of the component's interface, the `Settings` interface would logically be packed along with that interface rather than being bound to the component class so in such a case we would _not_ be looking at the above code snippet.

How do we handle the case we _are_ looking at without breaking encapsulation and making the component's _class_ visible to all?

Using the `Configuration` component from Fluid Tools, the above component implementation would look like this instead:
```
import org.fluidity.composition.Component;
import org.fluidity.foundation.Configuration;

@Component
final class MyComponentImpl implements MyComponent {

    private final int intProperty;
    …

    @Inject
    MyComponentImpl(final Configuration<Settings> configuration, …) {
        this(configuration.settings(), …);
    }

    MyComponentImpl(final Settings configuration, …) {
        this.intProperty = settings.intProperty();
        …
    }

    interface Settings {

        @Configuration.Property(key = "…", undefined = "…")
        int intProperty();

        …
    }
}
```

Here, rather than directly receiving its settings, the `MyComponentImpl` component receives them wrapped in a `Configuration` component, which, unlike the `Settings` interface, _is_ visible to all.

The `Configuration` component is informed of the `Settings` interface via a type parameter and internally implements that interface, using the data provided in its `@Configuration.Property` annotations to make calls to an optional [[property provider|User Guide - Foundation#fluid-tools-foundation_configuration_property-provider]].

The conversion from `Settings` method calls to property values goes as follows:
  * If a property provider _has_ been implemented, the `Configuration` component translates the `Settings` method call to a property provider call for the property specified by the `key` parameter of the `@Configuration.Property` annotation on the `Settings` method.
  * If the property provider returns _no_ value, or if _no_ property provider has been implemented, the `Configuration` component returns the value specified in the `undefined` parameter of the `@Configuration.Property` annotation on the `Settings` method.
  * Before the `Settings` method returns, the property value is converted to the return type of the method. Primitive types, collections, arrays, mappings and custom objects and interfaces are supported.

See the Java documentation of `org.fluidity.foundation.Configuration` for more details.

**Note**: if a [[property provider|User Guide - Foundation#fluid-tools-foundation_configuration_property-provider]] component _is_ present, all calls to methods of the settings interface get translated to calls to the property provider. If the underlying properties are static and the settings are accessed frequently, this is clearly a waste that should be avoided. If, on the other hand, the underlying properties can change dynamically then guaranteeing consistency among different properties may need some attention. Both of these cases can be handled by the use of the `DynamicConfiguration` instead of the plain `Configuration` component as discussed in the [[Dynamic Configuration|User Guide - Foundation#fluid-tools-foundation_scheduling_periodic-updates_dynamic-configuration]] section.

#### Unit Testing Configurable Components ####
In the basic example in the [[Component Settings|User Guide - Foundation#fluid-tools-foundation_configuration_component-settings]] section, we had a constructor that directly accepts the `Settings` interface. The presence of such constructor makes it unnecessary to mock the `Configuration` interface as that constructor can be used by test cases to pass a mocked `Settings` directly to `MyComponentImpl`.

In more involved cases, however, mocking the `Configuration` interface may become necessary. Fluid Tools offers a `MockConfiguration` class that simplifies unit testing of components in such cases.

Use of the `MockConfiguration` class involves the following patterns, with a hypothetical `SomeComponent` component that depends on `Configuration<SomeComponent.Settings>` with a hypothetical `SomeComponent.Settings` settings:
```
import org.fluidity.foundation.Command;
import org.fluidity.foundation.Configuration;
import org.fluidity.foundation.testing.MockConfiguration;
import org.fluidity.testing.Simulator;

import org.easymock.EasyMock;
import org.testng.annotations.Test;

public class SomeComponentTest extends Simulator {

    private final MockConfiguration.Direct<SomeComponent.Settings> configuration
        = MockConfiguration.direct(this, SomeComponent.Settings.class);
    …

    @Test
    public void testSomething() throws Exception {
        final int someProperty = …;
        …

        configuration.expectSettings(new Command.Operation<SomeComponent.Settings, Exception>() {
            public void run(final SomeComponent.Settings settings) throws Exception {
                EasyMock.expect(settings.someProperty()).andReturn(someProperty);
                …
            }
        });

        …

        final Configuration<SomeComponent.Settings> wrapper = configuration.get();

        // invoke some method on SomeComponent that requires
        // a Configuration<SomeComponent.Settings> object to work
        verify(new Task() {
            public void run() throws Exception {
                …
            }
        });
    }

    …
}
```

See the Java documentation of `org.fluidity.foundation.testing.MockConfiguration` for more details.

### Property Provider ###
The mechanism of reading properties is provided by an _optional_ implementation of the `PropertyProvider` component interface.

If no such component is present, setting methods return the default values configured in their `@Configuration.Setting` annotation.

See the Java documentation of `org.fluidity.foundation.Configuration` for more details.

## Scheduling ##
There is [basic timer](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Timer.html) in Java that allows execution of delayed and/or periodic tasks. That basic mechanism is _active_ in that it makes asynchronous calls to a user provided object.

To make asynchronous calls to an object, the timer mechanism must maintain a _hard reference_ to that object and that hard reference could be a problem, e.g., if you expect the object to be garbage collected wen you redeploy the application/module that created it.

Due to that _active_ nature of the basic timer, its utility is restricted to components:
  * with life cycle designed to _coincide_ with that of the host virtual machine, or
  * that manually manage the timer task to prevent it from interfering with their life cycle.

Fluid Tools surrounds that basic timer with a dependency injected, but _still_ active, `Scheduler` and adds a _passive_ [[data update mechanism|User Guide - Foundation#fluid-tools-foundation_scheduling_periodic-updates]] based on that scheduler.

In cases like those mentioned, use of the `Scheduler` is shown in the following code snippet, with `MyComponent` defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
import org.fluidity.composition.Component;
import org.fluidity.features.Scheduler;

@Component
final class MyComponentImpl implements MyComponent {

    private final Scheduler.Task.Control task;
    …

    MyComponentImpl(final Scheduler scheduler, …) {
        …
        final long delay = …;
        final long period = …;

        this.task = scheduler.invoke(delay, period, new Scheduler.Task() {
            public void run() throws Exception {
                …;
            }
        });
        …
    }

    …
}
```

See the Java documentation of `org.fluidity.features.Scheduler` for more details.

### Periodic Updates ###
The `Updates` component provides periodically updated on-demand snapshots of arbitrary data.

This component solves the hard reference problem mentioned in the [[Scheduling|User Guide - Foundation#fluid-tools-foundation_scheduling]] section by being _passive_; i.e., by _not_ maintaining a hard reference to user supplied objects.

This feature allows the `Updates` component to be used by components with a life cycle that does not coincide with that of the host virtual machine and that do not wish to manually manage the timer task associated with the periodic activity.

Use of the `Updates` component is shown in the following code snippet, with `MyComponent` defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section and `MyData` being whatever you want it to be:
```
import org.fluidity.composition.Component;
import org.fluidity.features.Updates;

@Component
final class MyComponentImpl implements MyComponent {

    private final Updates.Snapshot<MyData> snapshot;
    …

    MyComponentImpl(final Updates updates, …) {
        …
        final long period = …;

        this.snapshot = updates.snapshot(period, new Updates.Snapshot<MyData>) {
            public MyData get() {
                return …;
            }
        });
        …
    }

    …
}
```

Having the snapshot at hand e.g., in a private field, using the data is a matter of getting its latest snapshot and just using it:
```
final MyData data = snapshot.get();
…
```

See the Java documentation of `org.fluidity.features.Updates` for more details.

#### Dynamic Configuration ####
A practical application of the [[Periodic Updates|User Guide - Foundation#fluid-tools-foundation_scheduling_periodic-updates]] feature is [[component configuration|User Guide - Foundation#fluid-tools-foundation_configuration]] with periodically updating settings.

Using a component similar to the one discussed in the [[Configuration|User Guide - Foundation#fluid-tools-foundation_configuration]] section, working with a dynamically updating configuration snapshot would look like this:
```
import org.fluidity.composition.Component;
import org.fluidity.features.DynamicConfiguration;
import org.fluidity.features.Updates;

@Component
final class MyComponentImpl implements MyComponent {

    private final Updates.Snapshot<Settings> settings;
    …

    @Inject
    MyComponentImpl(final DynamicConfiguration<Settings> configuration, …) {
        this.settings = configuration.snapshot();
        …
    }

    interface Settings {

        @Configuration.Property(key = "…", undefined = "…")
        int intProperty();

        …
    }
}
```

Having the settings snapshot at hand, the self-consistent settings can be acquired with the following call:
```
final Settings settings = snapshot.get();
…
```

See the Java documentation of `org.fluidity.features.DynamicConfiguration` for more details.

#### Unit Testing Runtime Configurable Components ####
The `MockConfiguration` class mentioned in the [[Unit Testing Configurable Components|User Guide - Foundation#fluid-tools-foundation_configuration_component-settings_unit-testing-configurable-components]] section can also be used to simplify unit testing of components that use dynamic configuration.

No dynamic update mechanism is involved when testing such components, the values returned from settings interface methods are in full control of the test cases.

The use of `MockConfiguration` in this case involves the following patterns, with a hypothetical `SomeComponent` component that depends on `DynamicConfiguration<SomeComponent.Settings>` with a hypothetical `SomeComponent.Settings` settings:
```
import org.fluidity.foundation.Command;
import org.fluidity.foundation.Configuration;
import org.fluidity.foundation.testing.MockConfiguration;
import org.fluidity.testing.Simulator;

import org.easymock.EasyMock;
import org.testng.annotations.Test;

public class SomeComponentTest extends Simulator {

    private final MockConfiguration.Cached<SomeComponent.Settings> configuration
        = MockConfiguration.cached(this, SomeComponent.Settings.class);
    …

    @Test
    public void testSomething() throws Exception {
        final int someProperty = …;
        …

        configuration.expectSettings(new Command.Operation<SomeComponent.Settings, Exception>() {
            public void run(final SomeComponent.Settings settings) throws Exception {
                EasyMock.expect(settings.someProperty()).andReturn(someProperty);
                …
            }
        });

        …
        final DynamicConfiguration<SomeComponent.Settings> wrapper = configuration.get();

        // invoke some method on SomeComponent that requires
        // a DynamicConfiguration<SomeComponent.Settings> object to work
        verify(new Task() {
            public void run() throws Exception {
                …
            }
        });
    }

    …
}
```

See the Java documentation of `org.fluidity.foundation.testing.MockConfiguration` for more details.

## Utilities ##
Underlying Fluid Tools is a host of utilities that capture and simplify common tasks involved in many Java applications. The full list can be found in the Java documentation for the `org.fluidity.foundation` package but to give you some highlights, we collected a few of them in the following sections.

**Warning**: some code examples in these sections make use of closures; please read our [[introduction to closures|User Guide - Overview#overview_coding-practices_closures]] before inspecting these examples.

### Nested Archives ###
The demand for self-containing Java archives with not just class files and resources but complete Java archives packaged therein [has been around](http://www.google.com/search?q=nested+jars) ever since Java became more than a language for web gadgets.

Inroads have been made to tackle the problem, from re-packaging the contents of the smaller archives into a larger one instead of packaging the archives themselves, through implementing a custom _class_ loader to address the most burning aspect of the problem, to implementing a custom URL connection as an experiment – both of which enabled single level nesting –, but [very few](http://zamboch.blogspot.fi/2009/03/url-access-to-nested-jar-files.html) seem to have dug deep enough to find the central concept on which generic archive access functionality pivots: URL stream handlers.

The solution to nested archives offered by Fluid Tools is implemented solely as a custom [URL stream handler](http://docs.oracle.com/javase/6/docs/api/index.html?java/net/URLStreamHandler.html) and its [URL connection](http://docs.oracle.com/javase/6/docs/api/index.html?java/net/URLConnection.html) that together give access to nested archives, _at any depth_, to _any_ mechanism that can access URL content, such as the good old [URL class loader](http://docs.oracle.com/javase/6/docs/api/index.html?java/net/URLClassLoader.html) or the native [security policy file](http://docs.oracle.com/javase/6/docs/technotes/guides/security/PolicyFiles.html#FileSyntax) parser, that does _not_ depend on archive _[file](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/jar/JarFile.html)_ specific details.

The archives access functionality implemented at the fundamental level is exposed to applications by the `org.fluidity.foundation.Archives` and `org.fluidity.foundation.Archives.Nested` utility classes. The following examples are intended to give an overview of that functionality.

We have seen all over the internets well known libraries that _pretend_ to work with Java archives through URLs but still depend on the archives coming from archive _files_, and we have seen how severely that violation of the [Dependency Inversion Principle](http://www.objectmentor.com/resources/articles/dip.pdf) limited the re-usability of said libraries in contexts where Java archives were _not_ coming from archive files.

Obviously, the archives related utility classes in Fluid Tools do _not_ exhibit that limitation.

#### Discovering Archives ####
Most often, the desired archive is the one a certain class was loaded from. The URL of such an archive is returned by the following call:
```
final URL url = Archives.containing(SomeClass.class);
```

As a special case, the URL of the archive containing the `Archives` class itself is returned by this call:
```
final URL url = Archives.root();
```

#### Loading the Archive Manifest ####
A common reason to find an archive is to access its manifest. Given an archive URL, the archive manifest is returned by the following call:
```
final URL url = …;

final Manifest manifest = Archives.manifest(true, url);
```

As a special case, the values of a given list of attributes are returned by the following call, which _always_ returns the same number of attribute values as the number of attribute names listed:
```
final URL url = …;

final String[] attributes = Archives.attributes(true, url, "Attribute-1", "Attribute-2", …);

final String attribute1 = attributes[0];
final String attribute2 = attributes[1];
```

#### Reading the Contents of an Archive ####
Given an archive URL, you can iterate through the archive's contents with the following pattern:
```
final URL url = …;

Archives.read(true, url, new Archives.Entry() {

    // tells if a given entry should be read
    public boolean matches(final URL url, final JarEntry entry) throws IOException {
        …
        return true;
    }

    // can read entry content as a stream
    public boolean read(final URL url, final JarEntry entry, final InputStream stream) throws IOException {
        …
        return true;
    }
});
```

#### Descending into Archives ####
Archive nesting structure is captured in URLs, which can then be handled by any mechanism that works with URLs without depending on archive _file_ details, as mentioned in the [[Nested Archives|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives]] section.

The following code fragments show examples of acquiring URLs that point to some resource in an archive nested in other archives:
```
// the root archive
final URL root = …;

// URL pointing to level3.jar resource in level2.jar in level1.jar in the root archive
final URL level3 = Archives.Nested.formatURL(root, "level1.jar", "level2.jar", "level3.jar");

// URL pointing to file.txt in level3.jar in level2.jar in level1.jar in the root archive
final URL file = Archives.Nested.formatURL(level3, "file.txt");

// the same with a single call
assert Archives.Nested.formatURL(root, "level1.jar", "level2.jar", "level3.jar", "file.txt").equals(file);
```

URLs that point to nested archives can be used to load classes from by a `URLClassLoader`.

Among other things, with such URLs you could also descend into archives within an archive while [[exploring it|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives_reading-the-contents-of-an-archive]], recursively:
```
final URL archive = …;

Archives.read(true, archive, new Archives.Entry() {
    public boolean matches(final URL url, final JarEntry entry) throws IOException {
        …
        return true;
    }

    public boolean read(final URL url, final JarEntry entry, final InputStream stream) throws IOException {
        …
        Archives.read(true, Archives.Nested.formatURL(url, entry.getName()), this);
        …
        return true;
    }
});
```

#### Nested Dependencies ####
The URLs of a group of archives nested in the root archive, whose names are listed as a manifest attribute of that archive, can be acquired with the following call:
```
final Collection<URL> dependencies = Archives.Nested.dependencies(true, "custom-dependencies");
```

Archives nested in some archive other than the root can also be accessed the same way if you pass the URL of the archive as the first parameter:
```
final URL url = …;
final Collection<URL> dependencies = Archives.Nested.dependencies(true, url, "custom-dependencies");
```

The list of custom dependency names can be queried, with or without an URL, like above:
```
final String[] custom1 = Archives.Nested.list(true);
…
final URL url = …;
final String[] custom2 = Archives.Nested.list(true, url);
```

The URLs returned by the above calls point to the nested _archives_ and you can use them to [[iterate through the content|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives_reading-the-contents-of-an-archive]] of the archive, [[access specific entries|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives_descending-into-archives]] therein, or load classes and resources from using a `URLClassLoader`, like so:
```
import org.fluidity.foundation.ClassLoaders;
import org.fluidity.foundation.Lists;
import org.fluidity.foundation.Streams;

final Collection<URL> dependencies = …;
final ClassLoader loader = new URLClassLoader(Lists.asArray(URL.class, dependencies), …);

final Collection<URL> resources = ClassLoaders.findResources(loader, …);

final byte[] buffer = new byte[16384];
for (final URL url : resources) {
    final byte[] content = Streams.load(url.openStream(), buffer, true);
    …
}
```

Some of the Fluid Tools utilities used above are discussed in the [[Utilities|User Guide - Foundation#fluid-tools-foundation_utilities]] section.

The name of the corresponding manifest attribute is returned by the following call, irrespective of source archive:
```
final String attribute = Archives.Nested.attribute("custom-dependencies");
```

The [[Standalone JAR plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] can be used both to embed in the archive, and to list the names in the required manifest attribute of, a list of dependent archives, as discussed in the [[Nested Dependencies|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives_nested-dependencies]] section.

#### Caching ####
Handling nested archives can be rather computation intensive unless certain optimizations are performed. To counteract the effects of recursive decompression that would be required to access nested archives without any pre-processing, Fluid Tools loads and caches the root archive and any nested archive therein, on demand, in memory when an input stream is [acquired](http://docs.oracle.com/javase/6/docs/api/java/net/URLConnection.html#getInputStream()) for an URL that points to resource in a given root archive or a nested archive in it.

This caching is normally controlled by the [default caching flag](http://docs.oracle.com/javase/6/docs/api/java/net/URLConnection.html#getDefaultUseCaches()) of `URLConnection`, unless you manually change that flag for a particular URL connection _before_ acquiring its input stream:
```
final URL url = …;

final URLConnection connection = url.openConnection();
connection.setUseCaches(false);

final InputStream stream = connection.getInputStream();
```

The following convenience methods of `Archives` accept a `boolean` parameter that enables/disables URL connection caching for the respective operation. By passing `false` to these methods, you can achieve the same effect as the previous example, with the last call below being equivalent to the example above:
```
final URL url = …;

final Manifest manifest = Archives.manifest(false, url);
…
final String[] attributes = Archives.attributes(false, url, …);
…
Archives.read(false, url, new Archives.Entry() { … });
…
final InputStream stream = Archives.open(false, url);
```

**Note**: `URLClassLoader`s may do their own caching so you should also properly discard all `URLClassLoader` instances that were initialized with archives nested in the root archive in question to completely purge all URL caches related to that root archive from the system.

##### Cache Control #####
The caching flag of `URLConnection` controls what gets _into_ the in-memory archive cache without giving any mechanism to control what gets evicted from that cache.

To better control the contents of the in-memory archive cache, archive access can be bounded by a method call such that anything loaded into the cache within the scope of that method call will be automatically evicted from the cache when control leaves that method call. For example:
```
final String[] values = Archives.Cache.access(new Command.Process<String[], IOException>() {
    public String[] run() throws IOException {
        … // cache access

        return …;
    }
});
```

Archives accessed within an `Archive.Cache.access(…)` method call are cached against a cache _context_ that can be captured within the method call and the content of the cache can thus be retained even when the bounding method terminates, until the captured cache context, and the corresponding archive cache with it, is garbage collected.

For example:
```
final Object context = Archives.Cache.access(new Command.Process<Object, RuntimeException>() {
    public Object run() {
        … // cache access

        return Archive.Cache.capture(true);
    }
});

…

final String[] values = Archives.Cache.access(context, new Command.Process<String[], IOException>() {
    public String[] run() throws IOException {
        return …;
    }
});
```

The first cache access call, rather returning the result of some computation, returns the cache context. The second cache access call receives, as its first parameter, that cache context and will thus have available all archive content that have been cached by the first call.

See the Java documentation of `org.fluidity.foundation.Archives.Cache` for more details.

### Lazy Loading ###
Lazy loading, or deferred initialization, is a technique to postpone the performance of some heavy operation until the last possible moment. Here, we specifically mean _deferred instantiation_.

[Double-checked locking](http://en.wikipedia.org/wiki/Double-checked_locking), or _DCL_, is a technique to implement lazy loading and its bizarre implementation with volatile acquire/release semantics has been around since Java 5. Fluid Tools contains that esoteric DCL implementation and makes it available in a convenient package.

The code examples below operate with a class that is supposedly expensive to instantiate:
```
public final class HeavyObject {
    …
}
```

#### Explicit Lazy Loading ####
With explicit lazy loading, you directly call the DCL factory to acquire a lazily initialized reference to some object:
```
final Deferred.Reference<HeavyObject> reference = Deferred.reference(new Deferred.Factory<HeavyObject>() {
    public HeavyObject create() {
        return new HeavyObject(…);
    }
});

…

final HeavyObject instance = reference.get();
assert instance == reference.get();
```

##### Lazy-Loaded Labels #####
Computing some text may be expensive and sometimes it is beneficial to delay that computation until it is actually needed.

To support cases like that, Fluid Tools provides means to defer the computation of textual information in the form of `Deferred.Label` objects, which are useful when a method call to create a data holder object is _less expensive_ than the computation you need delayed.

In essence, deferred labels are simply objects with a single `toString()` method that computes some text.

Deferred labels are created by any of the `Deferred.label(…)` methods:
```
final Object label1 = Deferred.Label("this is message number %d", 1);
final Object label2 = Deferred.Label(new Deferred.Factory<String>() {
    public String create() {
        return Strings.formatClass(false, true, getClass());
    }
});
final Object label3 = Deferred.Label("this is message number %d for type %s", 2, label2);
```

For an example of using deferred labels, consider the case when you want to wrap exceptions thrown by some code and you want the wrapper exception to have a specific label that gives
information about what was attempted at higher levels that caused the exception at lower levels. In such a case, the computation of the error message is a waste in all but the _exceptional_ cases. If computing the error message is expensive, you might want to avoid that computation until it is actually necessary:
```
Object label = Deferred.label(new Deferred.Factory<String>() {
    public String create() {
        final Method method = …;
        final List<Object> arguments = …;
        return String.format("Error in method %s with arguments %s", method, arguments);
    }
});

Exceptions.wrap(label, null, …);
```

##### Lazy Reloading #####
A lazy-loaded reference allows you to invalidate the reference and get it re-initialized the next time it is dereferenced:
```
final Deferred.Reference<HeavyObject> reference = …; // as per the previous example

assert reference.invalidate() == null;

final HeavyObject instance = reference.get();

assert reference.invalidate() == instance;
assert reference.invalidate() == null;

assert instance != reference.get();
```

#### Lazy Dependency Injection ####
Fluid Tools allows injection of a lazily initialized dependency in two ways, discussed separately below. In addition to the `MyComponent` interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section, the examples for both cases assume the existence of a dependency that is lazily initialized:
```
public interface DeferredComponent {
    …
}
```

##### Injecting a Deferred Reference #####
This is the alternative to use when the component that the lazy loaded dependency is injected to _needs_ to interact with the lazily initialized reference to that dependency, _or_ when `DeferredComponent` is _not_ a Java interface.

The basic pattern is as follows:
```
import org.fluidity.composition.Component;
import org.fluidity.foundation.Deferred;

@Component
final class MyComponentImpl implements MyComponent {

    private final Deferred.Reference<DeferredComponent> reference;
    …

    MyComponentImpl(final Deferred.Reference<DeferredComponent> reference, …) {
        this.reference = reference;
        …
    }

    …

    public void doSomethingGreat() {
        final DeferredComponent dependency = reference.get();
    }
}
```

##### Injecting a Lazy Loading Proxy #####
This is the alternative to use when the component that the lazy loaded dependency is injected to does _not_ need to interact with the lazily initialized reference to that dependency, _and_ `DeferredComponent` _is_ a Java interface.

The basic pattern is as follows:
```
import org.fluidity.composition.Component;

@Component
final class MyComponentImpl implements MyComponent {

    private final DeferredComponent dependency;
    …

    MyComponentImpl(final @Defer DeferredComponent dependency, …) {
        this.dependency = dependency;
        …
    }

    …
}
```

### Dynamic Proxies ###
A dynamic proxy is a class that is created at run time to implement one or more interfaces. It is a very powerful tool with a correspondingly [crude API](http://docs.oracle.com/javase/6/docs/api/index.html?java/net/Proxy.html). Further, the native dynamic proxy support has a major omission and a smaller annoyance: proper handling of object identity, and excessive exception wrapping.

Fluid Tools aims at improving the `Proxy` API in both of these departments. The `Proxies` utility offers convenient methods to create proxies with default or custom object identity. A proxy created through that API:
  * does not need to handle invocations of the the `hashCode()`, `equals()`, or `toString()` methods;
  * does not throw the obscure exceptions like `UndeclaredThrowableException`;
  * derives all information you omit from those you provide;
  * does not need a type cast unless it implements multiple interfaces.

The simplest way to create a proxy is this, using the `MyComponent` interface from the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
final MyComponent component = Proxies.create(MyComponent.class, new InvocationHandler() {
    …
});
```

The most involved way to create a proxy is:
```
final ClassLoader loader = …;

final Class[] interfaces = { MyComponent.class, … };

final Proxies.Identity<MyComponent> identity = new Proxies.Identity<MyComponent>() {
    …
}

final MyComponent component = (MyComponent) Proxies.create(loader, identity, interfaces, new InvocationHandler() {
    …
});
```

#### Object Identity ####
The `hashCode()`, `equals()`, and `toString()` methods forward by the proxy to its invocation handler are automatically forwarded to the `identity` object assigned to the proxy.

If you do not explicitly supply an identity, a default one will be used. The default identity implements the identity methods as follows:
  * `hashCode()`: returns the proxy instance's identity hash code;
  * `equals()`: equality is based on proxy instance identity;
  * `toString()`: returns `"proxy[…]`" listing all interfaces the proxy implements.

To support cases when you need an object that does nothing other than implementing an interface, the `create` methods of the `Proxies` utility accept `null` for the invocation handler parameter. Since the returned proxy _will_have object identity anyway, you can use it in sets or as map keys, e.g., to represent special values, like "no value".

With an imaginary `Entry` interface, a "no entry" instance could be created like so:
```
private static final Entry NO_ENTRY = Proxies.create(Entry.class, null);
```

Calling any method on the returned object other those listed above will result in an exception.

#### Exceptions from a Proxy ####
Wrapping exceptions is a common practice to e.g., convert an exception to one that is throwable from a method it occurred in, or to give some higher level meaning to the exception.

When the exception occurs deep in a method call chain, excessive wrapping may occur. Run-time reflection accentuates this by being lenient in what you can throw from handlers and by wrapping exceptions in inconsistent ways and in various different wrappers.

Dynamic proxies often hide reflexive code, which makes proxies particularly prone to expose long exception chains.

Proxies created with the `Proxies` utility, however, do not exhibit that behavior. Exceptions thrown in any depth are caught, unwrapped and, if necessary, re-wrapped _once_ in an `Exceptions.Wrapper` before they are thrown from the proxy up the call chain.

For an example, consider the `FailingComponent` interface and its `fail()` method, which allows only `RuntimeExceptions` to be thrown:
```
public interface FailingComponent {
    void fail();
}
```

Using that method, the following code snippet demonstrates how proxies created with the `Proxies` utility handle long exception chains:
```
final Exception original = new Exception();

final FailingComponent component = Proxies.create(FailingComponent.class, new InvocationHandler() {
    public Object invoke(final Object proxy, final Method method, final Object[] arguments) throws Throwable {
        throw new InvocationTargetException(new UndeclaredThrowableException(original));
    }
});

try {
    component.fail();
} catch (final Exceptions.Wrapper wrapper) {
    assert wrapper.getCause() == original : wrapper;
}
```

Graceful handling of wrapped exceptions is discussed in the [[Exceptions|User Guide - Foundation#fluid-tools-foundation_utilities_exceptions]] section.

### Exceptions ###
Checked exceptions _may_ be a good thing but they are also a source of unnecessary complexity.

For an example, consider the following, somewhat contrived, code snippet where you need to throw a checked exception through a method that only allows unchecked ones:
```
public interface Transactions {

    void execute(Runnable command);
}
```
```
public class UserNotFoundException extends Exception {
    …
}
```
```
public class UserAuthenticationException extends Exception {
    …
}
```
```
public void checkUser(…) throws UserNotFoundException, UserAuthenticationException {
    final Transactions transactions = …;

    try {
        transactions.execute(new Runnable() {
            public void run() {
                try {
                    …
                    if (…) {
                        throw new UserNotFoundException(…);
                    }
                    …
                    if (…) {
                        throw new UserAuthenticationException(…);
                    }
                    …
                } catch (final RuntimeException e) {
                    throw e;
                } catch (final Exception e) {
                    throw new RuntimeException(e);
                }
            }
        });
    } catch (final RuntimeException e) {
        final Throwable cause = e.getCause();

        if (cause == null) {
            throw e;
        } else if (cause instanceof UserNotFoundException || cause instanceof UserAuthenticationException) {
            throw cause;
        } else {
            throw e;
        }
    }
}
```

This example may look complicated just to make a point but the fact is: wrapping exceptions properly is complicated and, thus, error prone. The resulting code is also _ugly_.

We have often run into cases where we had to implement complex exception wrapping and decided to make that a little more convenient.

Using the `Exceptions` utility, the last code snippet above could be rewritten like so:
```
public void checkUser(…) throws UserNotFoundException, UserAuthenticationException {
    final Transactions transactions = …;

    try {
        transactions.execute(new Runnable() {
            public void run() {
                Exceptions.wrap(new Command.Job<Exception>() {
                    …
                    if (…) {
                        throw new UserNotFoundException(…);
                    }
                    …
                    if (…) {
                        throw new UserAuthenticationException(…);
                    }
                    …
                });
            }
        });
    } catch (final Exceptions.Wrapper wrapper) {
        throw wrapper
            .rethrow(UserNotFoundException.class)
            .rethrow(UserAuthenticationException.class);
    }
}
```

Although the cryptic exception handler may look strange at first, the above code snippet is considerably less complex and error prone than the original. There is no explicit wrapping or unwrapping, and the cryptic syntax allows, in a succinct manner, listing and re-throwing _exactly_ those exceptions that _can_ be re-thrown.

As mentioned in the [[Exceptions from a Proxy|User Guide - Foundation#fluid-tools-foundation_utilities_dynamic-proxies_exceptions-from-a-proxy]] section, the `Exceptions` utility also unwraps common wrappers such as `InvocationTargetException`, `UndeclaredThrowableException`, and `PrivilegedActionException`.

The following example shows how to get the utility work with _other_ wrapper exceptions _in addition_ to those mentioned, using a `CustomWrapper` exception defined like so:
```
public class CustomWrapper extends Exception {

    public CustomWrapper(final Throwable cause) {
        super(cause);
    }
}
```
```
private final Exceptions.Tunnel tunnel = Exceptions.checked(CustomWrapper.class);
…
public void checkUser(…) throws UserNotFoundException, UserAuthenticationException {
    final Transactions transactions = …;

    try {
        transactions.execute(new Runnable() {
            public void run() {
                tunnel.wrap(new Command.Job<Exception>() {
                    … // code that wraps some exceptions in CustomWrapper
                });
            }
        });
    } catch (final Exceptions.Wrapper wrapper) {
        throw wrapper
            .rethrow(UserNotFoundException.class)
            .rethrow(UserAuthenticationException.class);
    }
}
```

**Note**: The `Exceptions` utility can only unwrap the _head_ of the exception chain. Wrappers in the middle cannot be unwrapped as the `initCause()` method of `Throwable` cannot be invoked to _reset_ the `Throwable`'s cause once it has been set.

Approaching from the other end, the `Exceptions` utility can also _use_ a custom wrapper, like the one in the previous example, to wrap checked exceptions:
```
public void doSomething(…) throws CustomWrapper {
    Exceptions.wrap(CustomWrapper.class, new Command.Job<Exception>() {
        … // code that throws checked exceptions
    });
}
```

See the Java documentation of `org.fluidity.foundation.Exceptions` for more details.

### Streams ###
Channels provide a simple means to copy the contents of one channel to another but the good old streams API makes the same operation somewhat lacking in convenience. Since we had to do stream copying here and there and did not like the idea to turn to a different API just to be able to copy data, we implemented stream copying as a standalone utility.

The following copy snippet shows how to copy the contents of one stream to another with the `Streams` utility:
```
final InputStream input = …;
final OutputStream output = …;

Streams.copy(input, output, new byte[16384], true, true);
```

The last two `boolean` parameters govern whether the input stream and the output stream will be closed after the copy operation, respectively.

Other convenience functions of the `Streams` utility allow reading/writing text/binary content to/from a stream, like so:
```
final InputStream input = …;

final byte[] content = Streams.load(input, new byte[1024], true);
```

The `boolean` parameter at the end tells whether the stream is to be closed after loading its content or not.

See the Java documentation of `org.fluidity.foundation.Streams` for more details.

### Lists & Arrays ###
The `Lists` utility implements general functionality to turn lists or arrays into delimited text. For example, the following call converts an array of numbers into a space delimited text:
```
final String text = Lists.delimited(" ", 1, 2, 3, 4, 5);
```

See the Java documentation of `org.fluidity.foundation.Lists` for more options and other convenience functions.

### Unit Testing ###
Unit testing objects with dependencies often requires the provision of mock objects in place of real dependencies. A few libraries exist that automate the creation of trainable mock objects and provide means to verify expectations set up for method calls on those mock objects.

The `Simulator` class in Fluid Tools simplifies the use of one of such libraries, [EasyMock](http://easymock.org), especially when _multiple_ mock objects are used. In addition, the `Simulator` offers means to create [[multi-threaded tests|User Guide - Foundation#fluid-tools-foundation_utilities_unit-testing_unit-testing-with-multiple-threads]] with mock objects in a controlled manner.

There are two distinct ways to use `Simulator`: a test class either extends the `Simulator` class, or uses an instance thereof. Extending is simpler but not always feasible, hence the alternative.

The primary function of `Simulator` is the management of multiple mock objects, which generally support the following operations:
  * _creation_,
  * setting up expectations on, or _training_,
  * _replaying_ the training patterns,
  * _verifying_ the expectations,
  * and _resetting_ the training patterns and expectations, or _discarding_ the mock object.

There are some general rules to observe when working with multiple mock objects:
  * replaying, verifying, and resetting must be performed _at the same time_ on _all_ mock objects involved;
  * the _replay_ and _verify_ operations always go in tandem with some functionality of the tested object being exercised in between;
  * the _reset_ operation must be invoked between tests to make sure old training patterns are cleared before new ones are laid down.

The `Simulator` class has been created to guarantee the observation of these rules, thus making the creation and maintenance of unit tests that much less error prone.

To demonstrate the use of mock objects with `Simulator`, consider the following example:
```
public interface MyComponent {

    void doSomething(Dependency dependency);

    interface Dependency { … }
}
```
```
import org.fluidity.composition.Component;

@Component
final class MyComponentImpl implements MyComponent {

    private final Dependency1 dependency1;
    private final Dependency2 dependency2;

    MyComponentImpl(final Dependency1 dependency1, final Dependency2 dependency2) {
        this.dependency1 = dependency1;
        this.dependency2 = dependency2;
    }

    public void doSomething(final Dependency dependency3) {
        … // do something with dependency1, dependency2, and dependency3
    }

    interface Dependency1 { … }

    interface Dependency2 { … }
}
```

The `MyComponentImpl` defined above will require mock objects with two distinct use patterns:
  * on one hand, the `MyComponentImpl.Dependency1` and `MyComponentImpl.Dependency2` dependencies are stored in a private field, clearly showing intent to use those dependencies throughout the life cycle of the object;
  * on the other hand, the `MyComponent.Dependency` parameter of the `doSomething(…)` method is is used only in that one method and thus can be discarded once the method completes.

These distinct use patterns for mock objects found in many test cases warrant the introduction of mock object _scopes_:
  * _dependency_ scope, where the mock object is used across _multiple_ test cases, as indicated by being stored by the object under test in an instance field; and
  * _argument_ scope, where the mock object is used only in a _single_ test case and then discarded, as indicated by _not_ being stored for later use by the object under test.

Mock objects for these distinct scopes are created by distinct `Simulator.MockObjects` instances, returned by the `Simulator.dependencies()` and `Simulator.arguments()` methods, respectively.

The following example shows how to use the `Simulator` to create a test case for the above component:
```
import org.fluidity.testing.Simulator;

import org.easymock.EasyMock;
import org.testng.annotations.Test

public class MyComponentImplTest extends Simulator {

    private final MockObjects dependencies = dependencies();

    private final MyComponentImpl.Dependency1 dependency1 = dependencies.normal(MyComponentImpl.Dependency1.class);
    private final MyComponentImpl.Dependency2 dependency2 = dependencies.normal(MyComponentImpl.Dependency2.class);

    private final MyComponent component = new MyComponentImpl(dependency1, dependency2);

    @Test
    public void testSomething() throws Exception {
        final MyComponent.Dependency dependency3 = arguments().normal(MyComponent.Dependency.class);

        EasyMock.expect(…).andReturn(…);    // expectations on dependency1
        EasyMock.expect(…).andReturn(…);    // expectations on dependency2
        EasyMock.expect(…).andReturn(…);    // expectations on dependency3

        verify(new Task() {
            public void run() throws Exception {
                component.doSomething(dependency3);
            }
        });
    }

    …
}
```

The general approach to unit testing as manifest in the above example is as follows:
  * creation of _dependency_ scoped mock objects,
  * instantiation of the object under test with dependency scoped mock objects – only possible if the object under test does _not_ use any of its mocked dependencies in its constructor –,
  * presence of test methods that, each:
    * create of _argument_ scoped mock objects in test cases,
    * set up expectations on the mock objects, and
    * verify the expectations while exercising some functionality of the object under test.

Within a test method, multiple sequences of expectations and verification may be present, as needed.

As the example shows, we used "normal" mock objects for the three interfaces used by the object under test.

In general, there are three kinds of mock objects:
  * _lenient_ mock objects – aka "nice" – that verify that all expected methods are invoked and return default values from unexpected ones;
  * _normal_ mock objects that verify that all expected methods are invoked and only those; and
  * _ordered_ mock objects – aka "strict" – verify that all expected methods are invoked, only those methods have been invoked, and they were invoked in the given order.

The three kinds of mock objects are created by the `lenient(…)`, `normal(…)`, and `ordered(…)` methods of a `Simulator.MockObjects` instance, respectively.

You rarely need any other than normal mock objects, which are the ones used in the above example.

#### Unit Testing with Multiple Threads ####
If writing multi-threaded code is hard, unit testing with multiple threads is probably even harder. To make it easier and less error prone to do so, the `Simulator` class in Fluid Tools allows the creation of multi-threaded unit tests with fine control over thread synchronization and object access.

First off, `Simulator.MockObjects` factories explicitly make mock objects thread _unsafe_ to avoid use of locks therein that would change the run-time semantics of multi-threaded code in ways that normally do not apply to real life.

For a reliable unit test with thread _unsafe_ mock objects and concurrent threads, the following simple rules _must_ be observed:
  * each concurrent thread must use a _distinct_ set of mock objects that are not used by another concurrent thread;
  * a mock object passed to the object under test in dependency scope must always be _composite_ of mock objects used in concurrent threads;
  * concurrency is addressed at the test method level – that is, threads are created and discarded for each thread that uses multiple threads.

The general pattern of a multi-threaded test method is as follows:
  1. the test method acquires a `Simulator.Threads` object;
  1. barriers are set up to create explicit points of synchronization among a select group of threads;
  1. the `Simulator.Threads` object is used to create code sequences that will be executed concurrently with the main thread;
  1. the concurrent code sequences use barriers set up previously to synchronize among one another;
  1. once all concurrent code sequences have been set up, the `Simulator.Threads` is used to start the required threads, execute some code sequence in the main thread, then wait for all threads to complete, and verify all expectations set on all mock objects involved.

##### Isolated Mock Access #####
To demonstrate the above with _no_ concurrent calls to mock objects, consider the following code:
```
import org.fluidity.foundation.Command;

public final class DeadLock {

    private final Object lock1 = new Object();
    private final Object lock2 = new Object();

    public void lock12(final Command.Job<Exception> checkpoint) throws Exception {
        synchronized(lock1) {
            checkpoint.run();

            synchronized(lock2) {
                System.out.println("lock12 - should not be printed in case of a dead-lock");
            }
        }
    }

    public void lock21(final Command.Job<Exception> checkpoint) throws Exception  {
        synchronized(lock2) {
            checkpoint.run();

            synchronized(lock1) {
                System.out.println("lock21 - should not be printed in case of a dead-lock");
            }
        }
    }
}
```

A cursory look at the above should reveal that if two threads happen to execute the `lock12(…)` and `lock21(…)` methods, respectively, in such a way that both acquire the first lock before they have a chance to acquire the second, they will wait forever in a deadly embrace called dead-lock.

To test that situation, we need two threads that are accurately synchronized at the carefully placed check points in the above code snippet, and a third thread to bail out if the first two wait too long to signify a dead-lock.

Although it does _not_ need to, the following example _will_, for demonstration purposes, use mock objects to synchronize threads at those check points:
```
import org.fluidity.foundation.Command;
import org.fluidity.testing.Simulator;

import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.TimeoutException;

import org.easymock.EasyMock;
import org.easymock.IAnswer;
import org.testng.annotations.Test;

public class DeadLockTest extends Simulator {

    @Test(expectedExceptions = TimeoutException.class)
    public void testDeadLock() throws Exception {
        final Threads threads = newThreads("dead-lock");

        final CyclicBarrier barrier = new CyclicBarrier(2);
        final IAnswer<Void> lineup = new IAnswer<Void>() {
            public Void answer() throws Throwable {
                threads.lineup(barrier, threads.time(10));
                return null;
            }
        };

        final DeadLock deadLock = new DeadLock();

        threads.concurrent(new Task.Concurrent() {
            public Task run(final MockObjects factory) throws Exception {
                final Command.Job<Exception> command = (Command.Job<Exception>) factory.normal(Command.Job.class);

                command.run();
                EasyMock.expectLastCall().andAnswer(lineup);

                return new Task() {
                    public void run() throws Exception {
                        deadLock.lock12(command);
                    }
                };
            }
        });

        threads.concurrent(new Task.Concurrent() {
            public Task run(final MockObjects factory) throws Exception {
                final Command.Job<Exception> command = (Command.Job<Exception>) factory.normal(Command.Job.class);

                command.run();
                EasyMock.expectLastCall().andAnswer(lineup);

                return new Task() {
                    public void run() throws Exception {
                        deadLock.lock21(command);
                    }
                };
            }
        });

        threads.guarantee(threads.time(20), (Task) null);
    }
}
```

Let us walk through the test method above:
  1. First, a `Simulator.Threads` object is created to be used throughout the test method.
  1. Then a barrier, and a canned response that uses that barrier, are created to be used when the checkpoints are reached by the concurrent threads in the locking methods of the object under test. The canned response use the barrier to "line up" the concurrent threads executing the canned response.
  1. After the object under test is created, two calls are made to `Simulator.Threads.concurrent(…)`, which do the followings:
    1. create an argument scoped mock object using the `Simulator.MockObjects` factory, provided to be used in the returned sequence of code _only_;
    1. set up an expectation on that mock object;
    1. create the sequence of code to be run concurrently that exercises some functionality of the object under test.
  1. Once these concurrent code sequences have been created, the treads executing them are unleashed, and all expectations set up in the method are verified, using one of the `Simulator.Threads` methods that serve that purpose.

The `Simulator.Threads.time(…)` calls produce millisecond based time values that are multiples of a configurable base time. The number passed to the method allows timing used within a test method to be _relative_.

On slower computers, you can adjust the _absolute_ duration of these relative time values by overriding the default 10 ms base time using the `timing.base.ms` system property when executing the test cases:
```
$ mvn test -Dtiming.base.ms=100
```

##### Concurrent Mock Access #####
As mentioned in the [[Unit Testing with Multiple Threads|User Guide - Foundation#fluid-tools-foundation_utilities_unit-testing_unit-testing-with-multiple-threads]] section, mock objects are _not_ thread safe, thus concurrent access to mock objects is _not_ supported directly and will cause random malfunction if attempted.

In cases where some mocked dependency of the object under test _needs_ to be invoked from concurrent threads, a composite must be created and passed to the object under test from mock objects that each are dedicated to one concurrent thread. The corresponding call to `Simulator.Threads.concurrent(…)` creates its own mock object for that dependency of the object under test and sets up expectations on that mock object to be fulfilled by the functionality exercised in the corresponding sequence of code.

To demonstrate this case, consider the following code:
```
public final class ConcurrentDelegate implements Runnable {

        private final Runnable delegate;

        private ConcurrentDelegate(final Runnable delegate) {
            this.delegate = delegate;
        }

        public void run() {
            delegate.run();
        }
    }
```

To verify that invocations of `ConcurrentDelegate.run()` complete without serializing the calls to its delegate, consider the following test:
```
import org.fluidity.testing.Simulator;

import org.easymock.EasyMock;
import org.easymock.IAnswer;
import org.testng.annotations.Test;

public class ConcurrentDelegateTest extends Simulator {

    private final Composite<Runnable> composite = composite(Runnable.class, dependencies().normal(Runnable.class));

    private final ConcurrentDelegate component = new ConcurrentDelegate(composite.dependency());

    @Test
    public void testConcurrentMocks() throws Exception {
        final Threads threads = newThreads("concurrent");

        final Task.Concurrent task = new Task.Concurrent() {
            public Task run(final MockObjects factory) throws Exception {
                final Runnable dependency = composite.normal();    // uses the supplied factory internally

                dependency.run();
                EasyMock.expectLastCall().andAnswer(new IAnswer<Object>() {
                    public Object answer() throws Throwable {
                        Thread.sleep(threads.time(10));
                        return null;
                    }
                });

                return new Task() {
                    public void run() throws Exception {
                        component.run();
                    }
                };
            }
        };

        for (int i = 0, count = Runtime.getRuntime().availableProcessors(); i < count; ++i) {
            threads.concurrent(task);
        }

        threads.guarantee(threads.time(15), (Task) null);
    }
}
```

The details to note in the above code snippet are as follows:
  1. The object under test is initialized with a _composite_ rather than a mock object.
  1. The composite is created _based on_ a mock object, and is used to create a new mock object for concurrent access for the dependency of the object under test represented by the composite.
  1. Each mock object that makes up the composite waits some time before returning from the expected call.
  1. A new threads will be started for each available processor core to concurrently execute the same sequence of code.
  1. The total time taken by all of these concurrent calls is verified not to take _much_ longer than a single call and certainly not as long as two serial calls would take.

As mentioned at the end of the [[Isolated Mock Access|User Guide - Foundation#fluid-tools-foundation_utilities_unit-testing_unit-testing-with-multiple-threads_isolated-mock-access]] section, you can adjust the _absolute_ duration of the relative time values used above by overriding the default 10 ms base time using the `timing.base.ms` system property when executing the test cases:
```
$ mvn test -Dtiming.base.ms=100
```

[[Next Section|User Guide - Applications]]
