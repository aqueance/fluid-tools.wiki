[[Previous Section|User Guide - Introduction]]
# Overview #
Before going into specifics, this section gives an overview of what Fluid Tools has to offer.

## Dependency Injection ##
As noted in the introduction, all object-oriented applications that contain more than one object at run time must solve this basic problem: _how will an object find others?_

Consider the following class:
```
public final class SomeObject {

    public void doYourThing() {
        final Dependency dependency = …?

        final Data data = dependency.getTheData();
        …
    }
}
```

An instance of `SomeObject` requires another object, `Dependency`, to function. How will it get one?

Dependency injection is an elegant answer to that question: _"That's none of its business."_

In practice, that simply means that the object receives, e.g., as constructor or method arguments, all other objects it needs; i.e., its dependencies are _injected_ through method parameters, like so:
```
public final class SomeObject {

    public void doYourThing(final Dependency dependency) {
        final Data data = dependency.getTheData();
        …
    }
}
```

Or so:
```
public final class SomeObject {

    private final Dependency dependency;

    public SomeObject(final Dependency dependency) {
        this.dependency = dependency;
    }

    public void doYourThing() {
        final Data data = dependency.getTheData();
        …
    }
}
```

### Dependency Injection Containers ###
There is nothing fancy about dependency injection in itself: it simply means that objects do not create, or reach out and grab, other objects they need to co-operate with but rather expect those to be given to them, normally via their constructor.

In essence, that is all dependency injection really is. In point of fact, nothing stops you from programmatically calling component constructors and thus instantiating every single node of a complex dependency graph.

There is, however, a much simpler way: using a dependency injection _container_ to do that for you.

You fill up a dependency injection container with component _classes_ and when you ask the container for an _instance_ of a component class it knows about, it goes ahead and figures out what other components it needs, instantiates those in the right order if they have not yet been instantiated, and hands you the component you asked for, possibly caching it for later use.

However, reaching _into_ a container like that is _not_ the use pattern dependency injection containers were invented for, but a remnant of a pre-container past creeping into the design.

Essentially, the container relieves you of the burden of instantiating components and that burden is normally much larger than it may at first sound. For instance, manually calling constructors is code that has to be maintained in the long run, and since constructors overloaded with the task of receiving component dependencies are prone to change as your design evolves, excessive manual instantiation will at some point inevitably begin to exert force against refactoring. The only place where manual instantiation of a component is not only acceptable but in fact [recommended](http://www.devtrends.co.uk/blog/how-not-to-do-dependency-injection-the-static-or-singleton-container) is the unit test cases for the component in question.

It is in your best interest to put _everything_ in the container that you possibly can. What you _can't_ put in it are objects created for you, out of your control. For instance, a servlet container will instantiate for you all servlets, filters, listeners, etc.

### Dependency Injection in Fluid Tools ###
An application based on Fluid Tools has a global dependency injection container hierarchy mapped one-to-one to a sub-tree of the class loaders used in the application, with the root dependency injection container associated with the highest level class loader that can load the necessary container bootstrap classes.

You configure the contents of a global container, root or its descendants, by the classes you make visible to the various class loaders in your application. How that is done depends entirely on the application and not Fluid Tools. The global dependency injection containers will follow the natural class visibility defined by the class loaders.

Population of the global containers is triggered by calls to `Containers.global(…)` from objects instantiated externally to the application, e.g., by the command line launcher or the servlet container, etc.

In addition to automatically populated global containers, you can freely create local containers that you can both manually populate and have Fluid Tools automatically populate for you.

For technical details on container hierarchies and dependency resolution, refer to the Javadoc of the `ComponentContainer` interface.

## Components ##
Let's consider the `SomeObject` class again from the [[Dependency Injection|User Guide - Overview#overview_dependency-injection]] section, but this time with an addition:
```
import org.fluidity.composition.Component;

@Component
public final class SomeObject {

    private final Dependency dependency;

    public SomeObject(final Dependency dependency) {
        this.dependency = dependency;
    }

    public void doYourThing() {
        final Data data = dependency.getTheData();
        …
    }
}
```

What you see here is one of the dependency injected variants of `SomeObject` shown earlier but with one annotation, `@Component`, added.

Using that one annotation, and the same one added to `Dependency`, a [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] configured in the enclosing module's Maven project descriptor turns `SomeObject` into a dependency injected component that when packaged in the project artifact and placed on the class path of a suitable application, will cause `SomeObject` to be
  * automatically found,
  * added to a component container,
  * gets its dependencies injected, and
  * can be injected as dependency to other components.

In other words, that one annotation and some common sense is all you need for automatic dependency injection to happen. There is no XML file to maintain, no interface to implement, no method to call, and no duplication of details to go out of sync with the changes as your design evolves.

The one limitation on the component implementations is that Fluid Tools expects one single primary implementation and at most one [[non-primary|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_default-implementation]] one, as determined by the `@Component` annotation, to be visible for the application of any component interface used therein.

In cases, however, when some interface is by design expected to have multiple implementations at the same time available, Fluid Tools offers the concept of component groups.

## Component Groups ##
As opposed to components that can only have one primary implementation in a dependency injection container, the concept of component groups cover the case where a component interface is _expected_ to have multiple implementations.

Consider the following code snippets:
```
import org.fluidity.composition.ComponentGroup;

@ComponentGroup
public interface ImageFilter {
    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentGroup;

@Component
final class ImageProcessor {

    ImageProcessor(final @ComponentGroup ImageFilter[] filters) {
        …
    }

    …
}
```

With the help of a [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] configured in the enclosing module's Maven project descriptor, and with the pre-requisite `@Component` annotation that turns `ImageProcessor` into a [[dependency injected component|User Guide - Overview#overview_components]], the `@ComponentGroup` annotation achieves the following:
  * `ImageFilter` becomes a component group interface and as a result, any class that implements `ImageFilter` will be a member of its component group.
  * `ImageProcessor` will receive an instance of all classes in the `ImageFilter` component group that are visible to `ImageProcessor`'s class loader.

## Service Providers ##
The [JAR file service provider specification](http://docs.oracle.com/javase/6/docs/technotes/guides/jar/jar.html#Service%20Provider) outlines the mechanism to discover on the class path implementations of some interface or extensions of some class.

The idea is great, although the chore of keeping a list of fully qualified class names in a text file consistent with reality makes the concept somewhat less than practical.

However, that same chore lends itself nicely to automation and that is exactly what Fluid Tools has to offer. If you need to work with JAR service providers, you may be happy to know that by annotating the service provider interface, or if you have no access to that, your service provider classes, with the `@ServiceProvider` annotation, the [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] at the heart of Fluid Tools will create and package in the project artifact the service provider file for you.

By way of an example, the bare `@ServiceProvider` annotation below will, all by itself, make the class discoverable as a JAR Service Provider by the [JAXP plugin mechanism](http://people.apache.org/~edwingo/jaxp-faq.html#pluggability).
```
import org.fluidity.composition.ServiceProvider;

@ServiceProvider
public final class MyDocumentBuilderFactory extends javax.xml.parsers.DocumentBuilderFactory {
    …
}
```

Fluid Tools goes a step further and allows you to qualify the service providers to provide isolation of types of service providers from one another. This is useful when you implement your own handling of these providers rather than delegating their discovery and instantiation to the [standard mechanism](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html).

## Component Context ##
Components are normally singletons in respect to a container hierarchy but sometimes it is desirable to have multiple instances created for a static set of circumstances, defined by _contexts_.

For example, most applications connect to one database and it suffices to have a single persistence manager or some such object managing connections to that one database. However, what if an application connects to more than one database?

The solution is to design the component – e.g., the persistence manager in this case – to have a separate instance for each context – e.g., database settings – defined in the application.

When encountering a dependency reference to _context dependent_ component, the context is computed and a unique instance specific to that particular context will be used to resolve the dependency.

When instantiating a component for a particular context, the context itself – e.g., the name of the database – is passed to the component, which can then use the context to configure itself.

## Scoped Components ##
In addition to the globally visible components that global containers are populated with and the components you manually populate your local containers with, you can define sets of components that are only visible to other components in the same sets.

Such a component set is identified by its _root_ component, which, when bound to a local container, triggers the automatic addition of all members of the set to that local container.

To put this in context, the global containers give your application a _static backbone_, component contexts allow your application to have separate component instances for a _static set of circumstances_, and scoped components allow your application to have separate component instances for a _dynamic set of circumstances_.

## Component Factories ##
The dependency injection container in Fluid Tools can, on its own, call an injectable constructor and populate the injectable fields of a component from other components available in that container or its ancestors.

To support cases where that mechanism is not sufficient, a _component factory_ can take on the responsibility of producing component instances.

## Component Interceptors ##
Component interceptors intercept dependency injection to _replace_ a component before it is injected as a dependency.

The term _interceptor_ comes from [Aspect-Oriented Programming](http://en.wikipedia.org/wiki/Aspect-oriented_programming) where it describes a chain of objects where each object wraps the next one to alter its behavior.

Applying that concept to dependency injection gives interceptors like the one that injects [[lazily instantiated|User Guide - Foundation#fluid-tools-foundation_utilities_lazy-loading_lazy-dependency-injection_injecting-a-lazy-loading-proxy]] components.

## Orthogonality of Features ##
The various features outlined above have been designed to be as independent as possible from one another; that is, in general, using one feature should not affect the use of any other feature. For instance, a [[context|User Guide - Overview#overview_component-context]] dependent component instantiated by a [[component factory|User Guide - Overview#overview_component-factories]] can at the same time be a member of a [[component group|User Guide - Overview#overview_component-groups]], too.

Full independence is not always possible or feasible, though. For instance, a component managed by the [[OSGi integration|User Guide - Overview#overview_osgi-integration]] layer may not at the same time belong to a [[component group|User Guide - Overview#overview_component-groups]] or depend on [[context|User Guide - Overview#overview_component-context]].

## OSGi Integration ##
While Fluid Tools offers static dependency resolution at a very fine granularity, OSGi offers dynamic service resolution at a rather coarse granularity, thus the two complement each other very well.

To support the integration of the two, Fluid Tools offers a mechanism to adapt to its dependency injected component management the OSGi service registry and notification mechanism.

## Maven Integration ##
Fluid Tools implements build-time component binding detection by means of a Maven plugin. Without that _composition plugin_ invoked as part of a build, dependency injection will not work at run time.

In addition to the composition related functions, Fluid Tools provides [[basic functionality|User Guide - Foundation]] that range from the mere useful to those sorely missing from the standard Java libraries.

In order for your application to take advantage of Fluid Tools, its project descriptors must declare dependencies to suitable Fluid Tools Java archives and configure a suitable plugin.

To simplify its use, Fluid Tools offers Maven archetypes to generate skeleton projects for the various cases described with more details in the [[Build Time|User Guide - Composition#fluid-tools-composition_build-time]] section.

## Coding Practices ##
Fluid Tools employs coding practices that may sound unusual. Most of these practices originate from [functional programming](http://en.wikipedia.org/wiki/Functional_programming) but proved to be very powerful tools in object-oriented context as well.

This section brings forth a few of these practices in order to shed light on the motivations behind their adoption.

**Caveats**: _excessive_ use of "functional programming idioms may lead to verbose, confusing, unreadable, and inefficient code". See the **Caveats** in the [Guava documentation](https://github.com/google/guava/wiki/FunctionalExplained) for more on this.

### Closures ###
Fluid Tools makes extensive use of single-method interfaces as method parameters to create _[higher-order functions](http://en.wikipedia.org/wiki/Higher-order_function)_.

The actual value of such a _function parameter_ is normally an instance of an anonymous inner class, which often refers to variables defined outside their body. For example:
```
final count = 100000;

final Runnable counter = new Runnable() {
    public void run() {
        for (int i = 0; i < count; ++i) {
            …
        }
    }
}

new Thread(counter).start();
```

Functions like the `Runnable` object above are called _[closures](http://stackoverflow.com/questions/4103750/closure-because-of-what-it-can-do-or-because-it-does/4103834#4103834)_.

For brevity, we are going to use the term _closure_ to refer to interface type method parameters and their actual values regardless of whether they refer to variables outside their bodies or not, whether they are named or not, or the number of methods the interface happens to have.

With that definition, the practical value of closures could be stated as follows:
> Closures allow you to capture small pieces of code and pass them to some other component for execution in a context that would not otherwise be present.

In our experience, not many Java developers are familiar with closures but many have seen anonymous inner classes, and it is the unfortunate combination of the anonymous inner class syntax and the lack of familiarity with closures that makes some developers recoil from the sight of closures in Java.

Despite their ungainly look, however, closures are way too powerful to be ignored on superficial grounds and we hope you will look past the syntactic aspects of closures and focus instead on their practical value when examining the code examples in the following sections.

#### Closure Example ####
Consider the case of transactional database queries. A database query is a piece of code that should be executed in the context of a database transaction, which makes it squarely fit the description of what closures allow you to do.

How would you _naïvely_ implement transactional database queries? Here's an example:
```
final int answer = 0;
final Connection connection = …;

try {
    final Transaction transaction = connection.begin();

    try {
        // do the queries
        answer = …;
        transaction.commit();
    } catch (final Exception e) {
        transaction.rollback();
    }
} finally {
    connection.release();
}
```

Now, consider how many serious bugs can be present in those few lines of code: not catching some exception, failing to commit or roll back the transaction, failing to release the connection, etc.

The possibility of so many problems warrant an investigation as to how that few lines of code could be encapsulated into a separate component that can then be extensively tested _once_ and then invoked wherever transactions are needed.

How would you do that?

Obviously, our solution involves a closure.
```
import static org.fluidity.foundation.Command.Function;

public interface Transactions {

    <T, E extends Exception> T execute(Command.Function<T, Connection, E> command) throws E;
}
```
```
final Transactions transactions = …; // most likely a dependency injected component

final int answer = transactions.execute(new Command.Function<Integer, Connection, Exception>() {
    public Integer run(final Connection connection) throws Exception {
        // do the queries
        return …;
    }
});
```

The above may be ugly but it is undeniably very succinct and, more importantly, bug-free in respect to transaction management.

### Statelessness ###
Another key practice taken directly from [functional programming](http://en.wikipedia.org/wiki/Functional_programming) is the avoidance of mutable object state.

In principle, not having mutable state offers important benefits for objects, including:
  * thread safety without thread synchronization overhead
  * stable object graph with reduced load on the garbage collector
  * no state to keep in sync with other state
  * no state to collide with in recursive calls
  * often simpler API

In practice, of course, some components _do_ have mutable state but with careful consideration of the implications.

An application based on Fluid Tools is viewed as a stable object graph that efficiently conducts a flow of data in the form of method parameters and return values. In this view, components of the object graph _transform_ the data that pass through them _without_ storing the data.

These concepts will manifest in small ways in the code examples in the following sections. For instance, you will rarely see non-`final` instance fields but you will see plenty of [[closures|User Guide - Overview#overview_coding-practices_closures]] to pass units of computation on method local data from one object to another.

[[Next Section|User Guide - Composition]]
