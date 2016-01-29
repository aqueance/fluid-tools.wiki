[[Previous Section|User Guide - Foundation]]

# Fluid Tools Applications #
When Fluid Tools is used in an application, its first role is to bootstrap a hierarchy of dependency injection containers, which will contain the components that, as an object graph, form the application's backbone.

There are two distinct ways to use Fluid Tools and they differ in _what_ triggers that bootstrap process:
  * When used as a _library_, the application launcher loads one or more _application_ classes first, some of which will, directly or indirectly, trigger the bootstrap process and establish thereby the rest of the application's object graph.
  * When used as a _framework_, the application launcher loads a _Fluid Tools_ class first, which immediately bootstraps the dependency injection containers and, as part of that, the application's object graph.

In addition to bootstrapping, application termination is also an event that Fluid Tools interested in and will only work in the presence of a component that allow execution of snippets of code when the application terminates.

Fluid Tools ships with such components for command line applications, web applications, and OSGi bundles. Other types of applications must supply such a component, the mechanics of which are discussed in the [[Generic Applications|User Guide - Applications#fluid-tools-applications_generic-applications]] section.

The following sections list the application types explicitly supported by Fluid Tools and describe how it can be used therein. Using Fluid Tools in an application _not_ listed is discussed in the [[Generic Applications|User Guide - Applications#fluid-tools-applications_generic-applications]] section.

## Web Applications ##
Since entry points to a web application are always instantiated by the web container, Fluid Tools can _only_ be used there as library unless the web container itself is based on Fluid Tools.

In any case, the dependency injection container life cycle is adapted to the web application's life cycle by an [event listener](http://docs.oracle.com/cd/E17802_01/products/products/servlet/2.5/docs/servlet-2_5-mr2/index.html?javax/servlet/ServletContextListener.html) provided by Fluid Tools.

For web applications that use Servlet API version 2.5 or earlier, the listener _must_ be configured in the web application's `web.xml` file, like so:
```
<?xml version="1.0"?>
<web-app id="simple-webapp" version="2.5"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
                             http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">

    <listener>
        <description>Manages the Fluid Tools container life cycle</description>
        <display-name>Fluid Tools Servlet Context Listener</display-name>
        <listener-class>org.fluidity.composition.web.ContextLifeCycleListener</listener-class>
    </listener>

    …
</web-app>
```

For web applications that use Servlet API version 3 or later, Fluid Tools provides the necessary `web-fragment.xml`.

The Maven setup for a web application is described in the [[Web Application API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_web-application-api]] section.

### Servlets, Servlet Filters, Event Listeners ###
Any class that needs access to dependency injected components but is instantiated by the web container is a [[boundary component|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_boundary-components]] and, as such, should have as little business logic as possible. A simple way to do that is to encapsulate its business logic in a static inner class that, in contrast with the boundary component in question, _can_ be dependency injected and, thus, easily unit tested.

For example, a dependency injected event listener may look like this:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.BoundaryComponent;

import javax.servlet.ServletContextListener;

public final class MyEventListener extends BoundaryComponent implements ServletContextListener {

    @Inject
    private Logic;

    …

    @Component
    static class Logic {
        …
    }
}
```

As another example, an HTTP servlet could like like this:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.Containers;

import javax.servlet.HttpServlet;

public final class MyHttpServlet extends HttpServlet {

    @Inject
    private Logic;

    public MyHttpServlet() {
        Containers.global(getClass().getClassLoader()).initialize(this);
    }

    …

    @Component
    static class Logic {
        …
    }
}
```

## OSGi Bundles ##
An OSGi bundle can use Fluid Tools either as a library, in which case the OSGi service registry will _not_ be used as component factory by the dependency injection containers of Fluid Tools, or as a framework, in which case it _will_.

When Fluid Tools is used as a library in an OSGi bundle, the bundle's activator directly or indirectly instantiates a [[boundary component|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_boundary-components]] to bootstrap the dependency injection containers for the bundle, at which point the story becomes one of using the Fluid Tools run-time in the bundle, which is extensively covered in the [[Run Time|User Guide - Composition#fluid-tools-composition_run-time]] section.

The rest of this section deals with the case when Fluid Tools is used as a framework.

When Fluid Tools is used as a framework, the bundle must _not_ specify its own bundle activator in the bundle's manifest but let the appropriate [[JAR manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]] do that instead. The bundle activator provided by Fluid Tools is described in the [[Managed Components|User Guide - Applications#fluid-tools-applications_osgi-bundles_managed-components]] section.

There are two ways to package an OSGi bundle, both of which are described in the [[OSGi Bundle API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_osgi-bundle-api]] section.

### Managed Components ###
The bundle activator provided by Fluid Tools bootstraps a dependency injection container that integrates to the OSGi service registry and its value lies in its ability to respond to the registration and de-registration of OSGi services depended on by components implemented in the bundle by instantiating and destroying them as their service dependencies become available or unavailable. In essence, this is a generalization of the [OSGi whiteboard pattern](http://www.osgi.org/wiki/uploads/Links/whiteboard.pdf) to cover dependency on OSGi services in general.

When coded against this dependency injection container,
  * components that depend on OSGi services implement the `BundleComponents.Managed` interface,
  * components that are themselves OSGi services implement the `BundleComponents.Registration` interface, which is an extension of `BundleComponents.Managed`, and
  * components that respond to OSGi service registration events implement the `BundleComponents.Registration.Listener` interface, which is also an extension of `BundleComponents.Managed`.

One component can implement any combination of the above interfaces and can thus take any or all of the corresponding roles at the same time. Please see the Java documentation of `org.fluidity.deployment.osgi.BundleComponents` for details and examples of each of these roles.

## Command Line Applications ##
Fluid Tools offers a [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] that can package a Maven module and all its dependencies into a single Java archive, and also offers a mechanism to bootstrap such a standalone application.

The standalone application may or may not use Fluid Tools as its designer sees fit. When such an application does use Fluid Tools, it can use it either as a library or as a framework.

### Dependency Injected Applications ###
Applications that use Fluid Tools as a library must configure their Maven JAR plugin to set a main class in the project artifact's manifest:
```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>…</version>

    <configuration>
        <archive>
            <manifest>
                <mainClass>…</mainClass>
          </manifest>
        </archive>
    </configuration>
</plugin>
```

The main class thus configured, when instantiated, will bootstrap the Fluid Tools dependency injection container hierarchy and act as the head of the application's dependency graph.

Applications that use Fluid Tools as a framework do _not_ specify a main class in the application archive's manifest but let the appropriate [[JAR manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]] do that instead, in which case the entry point to the application will be the single `@Component` annotated implementation of the `org.fluidity.deployment.cli.Application` provided by the application. For instance:
```
import org.fluidity.composition.Component;
import org.fluidity.deployment.cli.Application;

@Component
final class HelloWorld implements Application {

    public void run(final String[] arguments) {
        System.out.println("Hello World!");
    }
}
```

### Old School Applications ###
Applications that do not use Fluid Tools are, like the [[dependency injected applications|User Guide - Applications#fluid-tools-applications_command-line-applications_dependency-injected-applications]] that use Fluid Tools as a library, packaged by configuring their Maven JAR plugin to set a main class in the project artifact's manifest. The difference is that the configured main class does not depend, either directly or indirectly, on Fluid Tools other than the [[utilities|User Guide - Foundation#fluid-tools-foundation_utilities]] that will be present to provide the mechanism for handling nested archives.

## OSGi Applications ##
Using the [[Standalone JAR|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] Maven plugin and some supporting components, Fluid Tools makes it possible to package a complete OSGi application with its bundles as a single executable Java archive called an _OSGi application_. The application wrapper itself uses Fluid Tools as a framework but individual bundles may elect to use Fluid Tools either as a library or a framework, or not use it at all.

An OSGi application consists of bootstrap component provided by Fluid Tools, zero or more [[initialization|User Guide - Applications#fluid-tools-applications_osgi-applications_osgi-application-initialization]] components provided by the application developer, and one or more OSGi bundles, all embedded in the application archive.

The OSGi application bootstrap component exposes all Fluid Tools functionality through the framework class loader and thus it can use [[lean bundles|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_osgi-bundle-api_lean-bundles]].

See the [[OSGi Bundles|User Guide - Applications#fluid-tools-applications_osgi-bundles]] section regarding the use of Fluid Tools in the OSGi bundles.

### OSGi Application Configuration ###
The OSGi application can be configured at two levels: application level and deployment level. Application level configuration provides default settings across all deployments of that application while the optional deployment level configuration provides deployment specific settings.

The application level configuration comes, by default, from a Java properties file named `application.properties` that is expected to be packaged into the application archive. The [[OSGi application archetype|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_osgi-application-module]] demonstrates how that is done.

Alternatively, you can specify in the command line the _URL_ of the Java properties to use in place of the packaged `application.properties` like so:
```
$ java '-Dapplication.properties=${osgi.application.root}/config.ini' -jar ${project artifact}
```

The above example also demonstrates how to construct an URL that references a file packaged into the application archive. The `osgi.application.root` property is defined by the OSGi application bootstrap component provided by Fluid Tools and will be interpolated when referenced. [**TODO**: verify this]

The optional deployment level configuration is specified by the `deployment.properties` system property, which, when given, specifies the _URL_ that points to the Java archive containing deployment specific settings. These settings may override settings coming from the application level configuration. For example:
```
$ java -Ddeployment.properties=file:deployment.properties -jar ${project artifact}
```

Just like the `osgi.application.root` property, all properties specified in both the application level and the deployment level configuration are interpolated by the OSGi application bootstrap component. To refer, within the value of a property, to the value of another property, simply use the `${…}` notation.

### OSGi Application Initialization ###
To initialize the OSGi framework before the bundles are started, provide one or more implementations of the `org.fluidity.deployment.osgi.Initialization` interface either directly in the OSGi application module or in some of its Maven dependencies, but _not_ in an OSGi bundle.

The initialization components will be automatically placed in a [[component group|User Guide - Overview#overview_component-groups]] and thus found by the OSGi bootstrap component without you having to do anything other than implementing the `Initialization` interface and making sure Maven invokes the [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] on the containing module.

For example, the following initialization component sets up bundle start levels:
```
import org.fluidity.deployment.osgi.Initialization;

import org.osgi.framework.Bundle;
import org.osgi.framework.launch.Framework;
import org.osgi.framework.startlevel.BundleStartLevel;
import org.osgi.framework.startlevel.FrameworkStartLevel;

final class BundleStartLevels implements Initialization {

    public void initialize(final Framework framework, final Bundle... bundles) {

        // level 0: framework down
        int level = 0;

        // level 1: framework up but no bundle started
        framework.adapt(FrameworkStartLevel.class).setStartLevel(++level);

        // level >1: start level specified for bundles
        for (final Bundle bundle : bundles) {
            bundle.adapt(BundleStartLevel.class).setStartLevel(++level);
        }
    }
}
```

If [[Java security|User Guide - Applications#fluid-tools-applications_java-security]] is enabled, the above code will require the following permissions granted to the containing archive:
```
grant codebase "file:${java.class.path} {
  permission org.osgi.framework.AdaptPermission "(adaptClass=org.osgi.framework.startlevel.*)", "adapt";
  permission org.osgi.framework.AdminPermission "(id=0)", "startLevel";
  permission org.osgi.framework.AdminPermission "(id=*)", "execute,resolve";
}
```

As mentioned in the [[Implementing Component Groups|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-groups]] section, the order in which multiple independent initialization components are invoked is the order in which they can be instantiated.

## Generic Applications ##
Any kind of application wrappers are supported as long as a component is provided to notify Fluid Tools about the application's termination. For the application types listed above, Fluid Tools provides such a component but for application types not listed above, a custom implementation is necessary.

The custom component must implement the `ContainerTermination` interface. The functionality to implement is extremely simple:
  * maintenance of small code snippets, and
  * execution of these code snippets when the application terminates.

The component must use the `ContainerTermination.Jobs` component to manage and execute the code snippets. The following example demonstrates how addition and removal of code snippets are done:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.spi.ContainerTermination;
import org.fluidity.foundation.Command;

@Component
final class CustomTermination implements ContainerTermination {

    private final Jobs jobs;

    RuntimeTermination(final Jobs<CustomTermination> jobs) {
        this.jobs = jobs;
    }

    public void add(final Command.Job<Exception> job) {
        jobs.add(job);
    }

    public void remove(final Command.Job<Exception> job) {
        jobs.remove(job);
    }
}
```

**Note**: the type parameter of the `ContainerTermination.Jobs` dependency _must_ be the component's class.

The only thing missing from the above example is the execution of these code snippets, which is performed by a call to the `flush()` method of `ContainerTermination.Jobs`. How that is triggered is specific to the application type for which the above component is created.

## Java Security ##
Fluid Tools has built in support to make working with [Java security](http://docs.oracle.com/javase/6/docs/technotes/guides/security/) relatively simple. The scenario is as follows:
  1. individual archives contain their own permission requirements in a security policy file;
  1. when archives are packaged into a super archive, the individual security policy files are combined into one and that is then packaged into the super archive;
  1. when executing such a standalone archive, the URL stream handler provided by Fluid Tools is used by the security run-time to parse URLs in the combined security policy file that point to individual archives embedded in the executed super archive.

### Running with Security Enabled ###
The following command line parameters are used when executing a standalone archive with Java security enabled:
  * `-Djava.security.manager` to enable Java security,
  * `-Djava.security.policy=jar:file:${project artifact}!/META-INF/security.policy` to refer to the combined security policy,
  * `-Djava.protocol.handler.pkgs=org.fluidity.foundation` to allow referencing embedded archives in the security policy file, and
  * optionally, `-Djava.security.debug=policy`, to see what permissions are granted to what URL.

When referring to the project artifact, its _absolute_ path must be used for the entries in the security policy file to match up with the executed archive.

For example:
```
$ java -Djava.security.manager \
       -Djava.security.policy=jar:file:${project artifact}!/META-INF/security.policy \
       -Djava.protocol.handler.pkgs=org.fluidity.foundation \
       -jar "${project artifact}"
```

### Security Policy Files ###
The [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] that packages standalone archives processes and combines the optional security policy files it finds embedded in the artifacts that are packaged into the standalone archive. This allows listing of permissions required by each embedded Java archive individually by that archive itself without referring to the embedded location of that archive in the standalone application.

The location of these embedded security policy files is specified by the `Security-Policy` entry of the archive's manifest. The following POM snippet configures the Maven JAR plugin to set that manifest entry:
```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>

    <configuration>
        <archive>
            <manifestEntries>
                <Security-Policy>…</Security-Policy>
            </manifestEntries>
        </archive>
    </configuration>
</plugin>
```

The grant entries int the policy file, when present, should follow this pattern:
```
grant codebase "file:${java.class.path}" {
  permission …;
};
```

**Warning**: if you let Maven filter the security policy file, you _must_ escape the `java.class.path` reference in it, like `"file:\${java.class.path}"`, to make sure Maven leaves it as it is.

The [[standalone JAR plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] will place the combined security policy file under the same location it found one in the host artifact, or in `META-INF/security.policy` if the host artifact contained none. You can then use the generated policy file as a basis for your application's actual security policy file, or directly reference it using the JAR URL format when specifying the policy file embedded in the executable archive.

### OSGi Local Permissions ###
When the [[Maven plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] packages an OSGi bundle that _has_ an `OSGI-INF/permissions.perm` file in it, the local permissions listed therein will be combined with the permissions listed in all [[security policy files|User Guide - Applications#fluid-tools-applications_java-security_security-policy-files]] in the bundle's dependencies to form the bundle's OSGi local permissions and placed in `OSGI-INF/permissions.perm` of the generated bundle archive.

Bundle permissions can then be set up as per the OSGi specification using a custom `Initialization` component as described in the [[OSGi Application Initialization|User Guide - Applications#fluid-tools-applications_osgi-applications_osgi-application-initialization]] section.

If the bundle did _not_ originally have such a file, none will be generated either, in line with how OSGi treats the presence or absence of the local permissions file.

### Custom Permissions ###
Fluid Tools defines one custom permission, `org.fluidity.foundation.jarjar.AccessPermission`, to allow controlled access to archives; see the Java documentation for more details.

[[Next Section|User Guide - TroubleShooting]]
