[[Previous Section|User Guide - Overview]]

# Fluid Tools Composition #
This section lists the various practical aspects of dependency injection in Fluid Tools with concrete code examples related to those aspects.

Composition is implemented as two separate but co-operating parts – build-time components and run-time components –, which are dealt with separately in the next sections.

## Build Time ##
The build time components of Fluid Tools consist of _Maven project dependencies_ and _Maven plugins_, and some combination of these will be found in the Maven project descriptor of any code that uses Fluid Tools.

The specific roles of each are discussed first, and then the various Maven project types are described that use these dependencies and plugins.

In all `pom.xml` snippets, a reference will be made to a Maven property, `fluid.tools.version`. That property is expected to be defined by the [[root POM|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_root-project]] of the Maven project hierarchy and its value is expected to be the latest version of Fluid Tools, which is currently `1.0.0-SNAPSHOT`.

### Maven Dependencies ###
Fluid Tools offers various artifacts, used as Maven project dependencies, to suit specific needs. Some of these artifacts extend others and in such cases only the _extending_ artifact needs to be depended on; the one being extended will be transitively included by Maven.

The various Maven artifacts offered by Fluid Tools are discussed in subsequent sections.

#### Component API ####
The Component API is the core API of Fluid Tools with practically _no_ functionality actually implemented.

**Role**: This is the Maven artifact to use as dependency in all Maven projects that contain business logic rather than, say, test cases or application wrappers.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-component-api</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

#### Boundary API ####
The Boundary API extends the core [[Component API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_component-api]] of Fluid Tools with minimal code to bootstrap the application's dependency injection container(s).

**Role**: This is the Maven artifact to use as dependency in Maven projects that contain _general_ entry points to the application but are _not_ application wrappers.

General entry points to the application are classes loaded by some application container or launcher and load and/or initialize other parts of the application. Maven projects that _are_ application wrappers, such as one producing a WAR file, will use some other Maven artifact described in subsequent sections.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-boundary-api</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

#### Web Application API ####
The Web Application API extends the [[Boundary API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_boundary-api]] with a dependency injection container implementation and bootstrap facilities that integrate Fluid Tools to the web application life cycle.

**Role**: This is the Maven artifact to use as dependency in Maven projects that generate a WAR file.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-web-application</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

The web application's servlets, filters, and listeners are [[Boundary Components|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_boundary-components]] and should be implemented as described in the corresponding section.

See the [[Web Applications|User Guide - Applications#fluid-tools-applications_web-applications]] section for more details on web applications.

#### Command Line Application API ####
The Command Line Application API extends the [[Boundary API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_boundary-api]] with a dependency injection container implementation and its bootstrap facilities that integrate Fluid Tools to the command line application life cycle.

**Role**: This is the Maven artifact to use as dependency in Maven projects that generate a JAR file containing a command line application.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-cli-application</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

The use of this API normally involves implementing the `org.fluidity.deployment.cli.Application` class as discussed in the [[Command Line Applications|User Guide - Applications#fluid-tools-applications_command-line-applications]] section, and the use of the [[Standalone JAR|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] Maven plugin discussed in the corresponding section.

#### OSGi Bundle API ####
The OSGi Bundle API extends the [[Boundary API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_boundary-api]] with a dependency injection container implementation and its bootstrap facilities that integrate Fluid Tools to the OSGi bundle life cycle.

There are two variants of OSGi bundles supported by Fluid Tools: _standalone_ bundles and _lean_ bundles. These two variants are discussed separately in the following sections.

Regardless of the type, use of the OSGi Bundle API normally involves the creation of classes that indirectly implement the `org.fluidity.deployment.osgi.BundleComponents.Managed` interface, as described in the [[Managed Components|User Guide - Applications#fluid-tools-applications_osgi-bundles_managed-components]] section.

##### Standalone Bundles #####
Standalone OSGi bundles can be deployed in any standard compliant OSGi container, because they contain in their embedded class path all the necessary Fluid Tools functionality.

**Role**: This is the Maven artifact to use as dependency in Maven projects that generate an OSGi bundle intended to be deployed in any OSGi framework.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-osgi-bundle</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

##### Lean Bundles #####
Lean OSGi bundles do not contain in their embedded class path most of the necessary Fluid Tools functionality; rather, they expect those to be available through the OSGi framework class loader. Thus, a lean bundle _cannot_ be deployed in standalone OSGi containers, only in ones that themselves bootstrap Fluid Tools, like an OSGi application discussed in the [[OSGi Applications|User Guide - Applications#fluid-tools-applications_osgi-applications]] section.

**Role**: This is the Maven artifact to use as dependency in Maven projects that generate an OSGi bundle intended to be deployed in an OSGi _application_.

OSGi applications are discussed in the [[OSGi Applications|User Guide - Applications#fluid-tools-applications_osgi-applications]] section.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-osgi-bundle</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
    <scope>provided</scope>
</dependency>

<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>osgi-bundle-bootstrap-local</artifactId>
    <version>${fluid.tools.version}</version>
</dependency>
```

#### Generic Application API ####
The Generic Application API extends the [[Boundary API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_boundary-api]] with a dependency injection container implementation and its bootstrap facilities, but _without_ built-in life cycle support.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-generic-application</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
</dependency>
```

This dependency must be accompanied with an implementation of the `ContainerTermination` component to provide life cycle support and, normally, with the use of boundary components as described in the [[Boundary Components|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_boundary-components]] section.

#### Testing Support ####
Fluid Tools uses and extends [EasyMock](http://www.easymock.org/) to support unit testing of components and the Testing Support contains that extension.
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>fluid-tools-tests</artifactId>
    <version>${fluid.tools.version}</version>
    <type>pom</type>
    <scope>test</scope>
</dependency>
```

With this dependency, your test cases should extend `org.fluidity.tests.Simulator`, or use an instance thereof, and use the facilities it offers. The use of these facilities is discussed in the [[Unit Testing|User Guide - Foundation#fluid-tools-foundation_utilities_unit-testing]] section.

#### Additional Features ####
Fluid Tools offers some features that do not form part of its core run-time functionality.

Some of these features are offered as separate _API_ artifact and _implementation_ artifact.

##### API / Implementation Dependencies #####
The API artifact, when exists, makes available to the host project the interfaces necessary for the interaction with the optional features. The API artifact is used, in addition to the respective dependency listed in the previous sections, as dependency in all Maven projects that use the particular features of Fluid Tools unless the Maven project is an application wrapper:
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>…-api</artifactId>
    <version>${fluid.tools.version}</version>
</dependency>
```

The implementation artifact makes available to the host project the actual functionality of the particular features. The implementation artifact is used, in addition to the respective dependency listed in the previous sections, as dependency in all application wrapper Maven projects that assemble an application bundle from code that uses the particular features of Fluid Tools:
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>…-impl</artifactId>
    <version>${fluid.tools.version}</version>
</dependency>
```

##### Scheduling Support #####
The [[Scheduling|User Guide - Foundation#fluid-tools-foundation_scheduling]] feature, offered as separate API and implementation modules, provides periodic invocation and, based on that, [[periodic snapshots|User Guide - Foundation#fluid-tools-foundation_scheduling_periodic-updates]] of arbitrary state and, including periodic snapshots of [[dynamic|User Guide - Foundation#fluid-tools-foundation_scheduling_periodic-updates_dynamic-configuration]] [[configuration|User Guide - Foundation#fluid-tools-foundation_configuration]].

The following artifacts can be used as dependencies as described in [[API / Implementation Dependencies|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_api-implementation-dependencies]]:
  * `foundation-scheduling-api`
  * `foundation-scheduling-impl`

##### Logging Alternatives #####
Fluid Tools offers alternative logger implementations listed below, in addition to the default logger implementation that will be used if no dependency is explicitly made to an alternative logger implementation. The default logger implementation prints messages to standard out at all log levels and is useful for debugging.

The following _implementation_ artifacts can be used as Maven dependencies of application wrapper Maven projects:
  * `logging-slf4j-impl`: uses the [SLF4J](http://www.slf4j.org/) logging framework;
  * `logging-java-impl`: uses the [Java logging](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/logging/package-summary.html) framework;
  * `logging-commons-impl`: uses the Apache [commons-logging](http://commons.apache.org/logging/) framework;
  * `logging-sink-impl`: does not print any log messages; useful in test cases.

##### JAR Manifest Handlers #####
These artifacts are used as alternative dependencies of the [[Standalone JAR Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] to produce self-containing archives:
  * `jar-manifest-command-launcher-impl`: produces [[self-containing command line applications|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_command-line-application-module]];
  * `jar-manifest-osgi-bundle-impl`: produces [[self-containing OSGi bundles|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_osgi-bundle-module]].

##### Optional Utilities #####
As an optional feature, Fluid Tools implements a JMX based mechanism to invalidate cached [[logging levels|User Guide - Foundation#fluid-tools-foundation_logging_logging-levels]] and cause them to be reloaded at the next access.

To use this optional feature, use the following Maven dependency along with that one for the chosen [[logging framework|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_logging-alternatives]]:
```
<dependency>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>logging-jmx</artifactId>
    <version>${fluid.tools.version}</version>
</dependency>
```

### Maven Plugins ###
Some build time components of Fluid Tools are implemented as Maven plugins. The [[composition plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_composition-plugin]] collects and records component binding information, while the [[Standalone JAR plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]] makes creates self-containing application archives. In addition to these, a plugin is offered for non-production use to generate [[executable WAR|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-war-plugin]] archives.

#### Composition Plugin ####
The Composition Plugin is responsible for the discovery and recording of component binding information. Without the invocation of this plugin as part of a project build life cycle, no component implemented in the Maven project in question will be processed at build-time or, consequently, found at run time.

**Role**: Use this plugin in every Maven project that contains classes annotated with `@Component`, `@ComponentGroup`, or `@ServiceProvider`, or any class that implements an interface or extends a class annotated with `@ComponentGroup` or `@ServiceProvider`.

Assuming a properly [[root POM|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_root-project]] has been configured, use of this plugin is shown below:
```
<plugin>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>composition-maven-plugin</artifactId>
</plugin>
```

#### Standalone JAR Plugin ####
Java currently offers no standard mechanism to package and ship applications that consist of more than one Java archive. Fluid Tools offers such a mechanism in the form of self-containing executable Java archives.

**Role**: Use this Maven plugin with a suitable [[JAR manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]] in Maven projects that generate a standalone executable Java archive.

The Standalone JAR Plugin, essentially, copies the host project's transitive dependencies into the project artifact – or a new artifact with a configured classifier –, and invokes a JAR manifest handler to apply custom processing to the archive manifest.

The custom JAR manifest handler is provided as the dependency of the Standalone JAR Plugin. A list of these possible dependencies can be found in the [[JAR Manifest Handlers|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]] section.

Example use, assuming a properly [[root POM|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_root-project]] is configured:
```
<plugin>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>standalone-jar-maven-plugin</artifactId>

<!-- Uncomment this to produce a new artifact with the given classifier instead of overwriting the project artifact.
    <configuration>
        <classifier>app</classifier>
    </configuration>
-->

    <dependencies>
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>jar-manifest-…-impl</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>
    </dependencies>
</plugin>
```

##### Additional Dependencies #####
The Standalone JAR plugin, by default, includes all _active_ transitive dependencies that is, ones that are in the main `<dependencies/>` section of the POM and in that of all active profiles.

The plugin also provides a mechanism to include additional dependencies and make their list available to the packaged application.

Take a look at the following POM snippets:
```
<project …>
…
    <profiles>
        <profile>
            <id>custom-dependencies</id>
            <activation><activeByDefault>true</activeByDefault></activation>

            <dependencies>
                <dependency>
                    <groupId>${some artifact group ID}</groupId>
                    <artifactId>${some artifact artifact ID}</artifactId>
                    <version>${some artifact version}</version>
                    <scope>provided</scope>
                    <optional>true</optional>
                </dependency>
            </dependencies>
        </profile>
…
    </profiles>
…
    <build>
        <plugins>
…
            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

                <executions>
                    <execution>
                        <goals><goal>include</goal></goals>

                        <configuration>
                            <profiles>
                                <profile>custom-dependencies</profile>
                            </profiles>
                        </configuration>
                    </execution>
                </executions>
…
            </plugin>
…
        </plugins>
    </build>
```

With some of the usual plugin configuration for the Standalone JAR Plugin omitted for brevity, you find three new details above. These are, in order of appearance:
  * an _[[always active|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin_additional-dependencies_always-active-profile]]_ profile with the ID `custom-dependencies` containing an _[[optional|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin_additional-dependencies_optional-dependency]]_ dependency with _[[provided|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin_additional-dependencies_provided-scope]]_ scope,
  * the `include` goal in the Standalone JAR Plugin `goals` list,
  * a list of `profiles` in the Standalone JAR Plugin configuration containing the single item, `custom-dependencies`, that exactly matches the ID of the profile shown in the example.

When the `include` goal of the Standalone JAR Plugin is invoked, it will look up all profiles with the listed IDs. For each such profile, the plugin then computes the transitive closure of the dependencies listed therein and embeds all dependencies in that closure in the generated archive.

The list of dependencies included by this mechanism for a given profile ID can then be looked up at run time using the code shown in the [[Nested Dependencies|User Guide - Foundation#fluid-tools-foundation_utilities_nested-archives_nested-dependencies]] section, with the `"custom-dependencies"` profile ID from the above POM snippet as the parameter to the method call shown there.

###### _Always Active_ Profile ######
The reason the profile is always active is that some of the additional dependencies are expected to be produced as part of the same build that the shown project is part of, and the corresponding dependencies listed in the profile must be visible to the Maven reactor that calculates the build order. Making the profile active forces the reactor to consider the dependencies listed in the profile when computing the build order.

###### `Provided` Scope ######
The reason the additional dependencies have `provided` scope is that, normally, these additional dependencies should _not_ be processed as main project dependencies by the Standalone JAR Plugin. However, since the profile that contains these dependencies is [[always active|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin_additional-dependencies_always-active-profile]], the `provided` scope makes the corresponding dependency ignored by Maven when processing the main dependencies of the project.

###### `Optional` Dependency ######
The reason for the `optional` flag being set for additional dependencies is that transitive dependencies often should _not_ be included along with the listed additional dependency and Maven does not compute the transitive closure for dependencies marked as `optional`.

#### Standalone WAR Plugin ####
The Standalone WAR Plugin produces a WAR file that embeds a Jetty server, and a command line launcher that bootstraps that Jetty server, deploys its containing WAR file – and other WAR files listed in the command line –, and starts the Jetty server to optionally listen on a port configured with the `-http <integer>` parameter on the command line.

**Role**: Use this Maven plugin in Maven projects that generate a WAR to make the WAR file executable.

This plugin is not meant for production use as it lacks many features needed for a production system such as configurability.

The Maven project configuration for the Standalone WAR Plugin looks as follows:
```
<plugin>
    <groupId>org.fluidity.platform</groupId>
    <artifactId>standalone-war-maven-plugin</artifactId>
    <version>${fluid.tools.version}</version>

<!-- Uncomment to make execution-only WAR; trims some off the WAR size
    <configuration>
        <commandLineOnly>true</commandLineOnly>
    </configuration>
-->

    <executions>
        <execution>
            <goals><goal>standalone</goal></goals>
        </execution>
    </executions>

    <dependencies>
…
    </dependencies>

</plugin>
```

A more detailed example is given in the [[Executable Web Application Module|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_executable-web-application-module]] section.

### Maven Project Types ###
This section lists the various Maven project types that Fluid Tools application may use. For most of these project types, Fluid Tools provides Maven archetypes to generate the skeleton POM.

Some of the archetypes, in addition to giving you a baseline POM, generate sample Java code as well. To get rid of the generated sample code, use the following command on a Unix system, substituting the placeholder with the artifact ID of the generated project:
```
$ find ${project artifact ID} -name \*.java -exec rm {} \;
```

Some archetypes produce executable Java archives and sample commands are given to show how the packaged application is invoked. In cases like that, we refer to the generated archive by the `${project artifact}` term, like so:
```
$ java -jar ${project artifact}
```

#### Root Project ####
The root project is responsible for the provision of default project wide settings, such as plugin configuration and global properties. As such, the root POM of a Fluid Tools project typically defines the `fluid.tools.version` property and provides default configuration to the Fluid Tools Maven plugins that are meant for production:
```
<project …>
…
    <prerequisites>
        <maven>3.1.0</maven>
    </prerequisites>

    <properties>
        <fluid.tools.version>…</fluid.tools.version>
        <osgi.specification.version>4.3.0</osgi.specification.version>
        <osgi.import.core>org.osgi.framework;version=1.4</osgi.import.core>
    </properties>

<!-- Allows specifying the target repository as -DaltDeploymentRepository
     (http://maven.apache.org/plugins/maven-deploy-plugin/deploy-mojo.html)
    <distributionManagement>
        <repository>
            <id>dummy</id>
            <name>Dummy</name>
            <url>dummy</url>
        </repository>
    </distributionManagement>
-->
…
    <build>
        <pluginManagement>
            <plugins>
…
                <plugin>
                    <groupId>org.fluidity.platform</groupId>
                    <artifactId>composition-maven-plugin</artifactId>
                    <version>${fluid.tools.version}</version>

                    <executions>
                        <execution>
                            <goals><goal>process-annotations</goal></goals>
                        </execution>
                    </executions>
                </plugin>

                <plugin>
                    <groupId>org.fluidity.platform</groupId>
                    <artifactId>standalone-jar-maven-plugin</artifactId>
                    <version>${fluid.tools.version}</version>

                    <executions>
                        <execution>
                            <goals><goal>standalone</goal></goals>
                        </execution>
                    </executions>
                </plugin>

            </plugins>
        </pluginManagement>
…
    </build>
</project>
```

A somewhat more elaborate version of the above POM is generated by the `fluidity-root-module` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-root-module\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

#### Interface Module ####
An interface module is one of a pair of modules, split into interface and implementation, that together implement some functionality. The benefits of such splitting are subtle and may not be immediately obvious, especially in small projects. The concept is similar to the interface-implementation split encouraged in the [Dependency Inversion Principle](http://www.objectmentor.com/resources/articles/dip.pdf) but applied to Maven artifacts rather than classes.

One obvious practical benefit of the interface-implementation split in Maven module level is that it makes the `-amd` Maven command line switch the powerful tool that it was meant to be, as any module that depends on the _interface_ module (only) will _not_ be required to be rebuilt due changes in the corresponding _implementation_ module.

The recommended Maven project setup is as follows. The listed dependency on the [[Component API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_component-api]] allows the interface module to use Fluid Tools while the plugin configuration is a build optimization to disable unit test related build steps altogether since an interface module contains no code to unit test:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-component-api</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>
…
    </dependencies>
…
    <build>
        <plugins>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>

                <executions>
                    <execution>
                        <id>default-testCompile</id>
                        <phase>none</phase>
                    </execution>
                </executions>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>

                <executions>
                    <execution>
                        <id>default-test</id>
                        <phase>none</phase>
                    </execution>
                </executions>
            </plugin>
…
        </plugins>
    </build>
</project>
```

The above POM and a sample component interface are generated by the `fluidity-api-module` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-api-module\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

#### Implementation Module ####
The implementation module is one of a pair of modules, split into interface and implementation, that together implement some functionality. The module split is further discussed in the [[Interface Module|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_interface-module]] section.

The implementation module depends on the interface module as it contains the Java interfaces or classes that contents of the implementation module refer to. Hence, the interface module will inevitably appear in the dependencies section of the implementation module's POM, the skeleton of which looks as follows, with the `${interface module artifact ID}` placeholder appropriately substituted:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>${interface module artifact ID}</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-tests</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>
…
    </dependencies>
…
    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

        </plugins>
…
    </build>
</project>
```

The dependency on [[Testing Support|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_testing-support]] pulls in the features of Fluid Tools discussed in the [[Unit Testing|User Guide - Foundation#fluid-tools-foundation_utilities_unit-testing]] section.

The above POM and a sample component implementation, along with its unit tests, are generated by the `fluidity-impl-module` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -DapiArtifactId=${interface module artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-impl-module\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

#### Old School Modules ####
The term "old school module" is used to describe a Maven project that is _not_ split into interface and implementation modules but incorporates both functions.

In respect to the Maven project descriptor, the only difference between an old school module and an [[implementation module|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_implementation-module]] is the absence in the former of a dependency on a corresponding [[interface module|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_interface-module]], and the consequent presence of a dependency on the [[Component API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_component-api]]. Thus, the skeleton POM looks as follows:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-component-api</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-tests</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>
…
    </dependencies>
…
    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

        </plugins>
…
    </build>
</project>
```

#### Command Line Application Module ####
The [[Standalone JAR Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]], with the help of the `jar-manifest-command-launcher-impl` [[manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]], can generate a self-containing command line Java application that can be shipped as a single executable Java archive that contains, embedded and _unmodified_, all the Java archives it needs to run.

The skeleton Maven project descriptor for such an application looks so:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

<!-- Uncomment and modify to make available to the application a suitable logging framework.
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>logging-commons-impl</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>

        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
            <version>1.1.1</version>
        </dependency>
-->
…
    </dependencies>
…
    <build>
…
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

<!-- Uncomment to produce a new artifact with the given classifier.
                <configuration>
                    <classifier>app</classifier>
                </configuration>
-->

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>
…
        </plugins>
    </build>
</project>
```

The above POM and a sample application are generated by the `fluidity-standalone-jar` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-standalone-jar\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

To run the application produced by the module, simply execute the project artifact it generates, like so:
```
$ java -jar ${project artifact}
```

See the [[Command Line Applications|User Guide - Applications#fluid-tools-applications_command-line-applications]] section for more details.

#### OSGi Bundle Module ####
The [[Standalone JAR Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]], with the help of the `jar-manifest-osgi-bundle-impl` [[manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]], can generate a self-containing OSGi bundle that contains, embedded and _unmodified_, all the Java archives it needs.

As discussed previously in the [[OSGi Bundle API|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_osgi-bundle-api]] section, there are two variants of Fluid Tools based OSGi bundles: _[[standalone|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_osgi-bundle-api_standalone-bundles]]_ and _[[lean|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_osgi-bundle-api_lean-bundles]]_.

Standalone OSGi bundles need not be based on Fluid Tools as OSGi natively supports Java archives embedded in the bundle archive. However, the concept of lean bundles applies only to Fluid Tools based OSGi bundles.

The POM for both variants and the accompanying sample application are generated by the `fluidity-osgi-bundle` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-osgi-bundle\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

The generated POM contains the differences between the two variants in Maven profiles that are toggled, at build time, by the presence or absence of the `-Dstandalone-bundles` parameter specified in the Maven command line. To permanently fix the choice between the two, follow the recommendation in the generated POM and move the contents of the chosen profile into the main section of the POM and then delete the profiles.

To use the produced OSGi bundle, declare it as a dependency of a [[standalone OSGi application|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_osgi-application-module]] as shown below with the same placeholders as used before or, in the case of a standalone bundle, ship it to be deployed to any standard compliant OSGi container.
```
<dependency>
    <groupId>${project group ID}</groupId>
    <artifactId>${project artifact ID}</artifactId>
    <version>${project version}</version>
    <scope>runtime</scope>
    <optional>true</optional>
    <classifier>bundle</classifier>
</dependency>
```

##### OSGi Bundle Manifest Entries #####
The OSGi bundle manifest handler configured in the POMs below will provide default values to all of the mandatory and some of the optional OSGi manifest attributes. You can override them as the POM skeletons below show.

##### Version Numbers in Manifest Entries #####
Some OSGi manifest attributes make use of version numbers, which must conform to the OSGi version number specification. Since the OSGi specification is stricter than the version number conventions of Maven, many valid Maven project versions are invalid in OSGi.

To enable the use of Maven version numbers in OSGi manifest entries, the OSGi manifest handler converts to a version number that conforms to the OSGi specification the value any property referenced with `${version:…}` syntax in OSGi manifest entries.

An example of such a property reference is given in the POM skeletons below for the `Export-Package` OSGi manifest header.

##### Standalone OSGi Bundle Skeleton POM #####
The skeleton POM for a _standalone_ bundle looks so:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.osgi</groupId>
            <artifactId>org.osgi.core</artifactId>
            <version>${osgi.specification.version}</version>
            <scope>provided</scope>
        </dependency>

<!-- Add the dependencies of the bundle, e.g.:
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>some-bundle-dependency</artifactId>
            <version>${project.version}</version>
        </dependency>
-->

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-osgi-bundle</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

<!-- Uncomment and modify to make available to the bundle a suitable logging framework.
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>logging-commons-impl</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>

        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
            <version>1.1.1</version>
        </dependency>
-->
…
    </dependencies>
…
    <build>
…
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>

                <configuration>
                    <archive>
                        <manifestEntries>
                            <Import-Package>${osgi.import.core}</Import-Package>
<!-- Sample package export:
                            <Export-Package>${project.groupId};version=${version:project.version}</Export-Package>
-->
                            <Bundle-RequiredExecutionEnvironment>J2SE-1.5</Bundle-RequiredExecutionEnvironment>
                        </manifestEntries>
                    </archive>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

<!-- Comment out to overwrite the original artifact rather than creating a new one with the given classifier. -->
                <configuration>
                    <classifier>bundle</classifier>
                </configuration>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-osgi-bundle-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>
…
        </plugins>
    </build>
</project>
```

##### Lean OSGi Bundle Skeleton POM #####
The skeleton POM for a _lean_ bundle looks so:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.osgi</groupId>
            <artifactId>org.osgi.core</artifactId>
            <version>${osgi.specification.version}</version>
            <scope>provided</scope>
        </dependency>

<!-- Add the dependencies of the bundle, e.g.:
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>some-bundle-dependency</artifactId>
            <version>${project.version}</version>

            <exclusions>
                <exclusion>
                    <groupId>org.fluidity.platform</groupId>
                    <artifactId>fluid-tools-component-api</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
-->

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-osgi-bundle</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>osgi-bundle-bootstrap-local</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>
…
    </dependencies>
…
    <build>
…
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>

                <configuration>
                    <archive>
                        <manifestEntries>
                            <Import-Package>${osgi.import.core}</Import-Package>
<!-- Sample package export:
                            <Export-Package>${project.groupId};version=${version:project.version}</Export-Package>
-->
                            <Bundle-RequiredExecutionEnvironment>J2SE-1.5</Bundle-RequiredExecutionEnvironment>
                        </manifestEntries>
                    </archive>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

<!-- Comment out to overwrite the original artifact rather than creating a new one with the given classifier. -->
                <configuration>
                    <classifier>bundle</classifier>
                </configuration>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-osgi-bundle-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>
…
        </plugins>
    </build>
</project>
```

#### OSGi Application Module ####
The [[Standalone JAR Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-jar-plugin]], with the help of the `jar-manifest-command-launcher-impl` [[manifest handler|User Guide - Composition#fluid-tools-composition_build-time_maven-dependencies_additional-features_jar-manifest-handlers]], can generate a self-containing OSGi application archive that can be shipped as a single executable archive with set of OSGi bundles embedded in it that, when the application is started, are deployed in an embedded OSGi framework.

When the OSGi application start, the OSGi framework to start is discovered through the [standard](http://www.osgi.org/javadoc/r4v42/org/osgi/framework/launch/FrameworkFactory.html) JAR Service Provider mechanism, thus the choice of OSGi framework used is simply made through a Maven dependency.

The OSGi application requires an OSGi 4.3 compliant framework and Fluid Tools has been tested with [Eclipse Equinox 3.8](http://download.eclipse.org/equinox/drops/R-3.8-201206081400/) and that is reflected in the skeleton POM below.

The embedded OSGi container will export through its class loader all shareable Fluid Tools classes thus it is _highly_ recommended to use the [[lean|User Guide - Composition#fluid-tools-composition_build-time_maven-project-types_osgi-bundle-module_lean-osgi-bundle-skeleton-pom]] version of Fluid Tools based OSGi bundles in an OSGi application.

The skeleton POM for an OSGi application looks so:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>osgi-application-bootstrap</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>

        <dependency>
            <!--
            Manual download from http://download.eclipse.org/equinox/
            Empty POM will suffice.

            Equinox versions earlier than 3.7 cannot be embedded.
            -->
            <groupId>org.eclipse</groupId>
            <artifactId>equinox</artifactId>
            <version>3.8</version>
        </dependency>

<!-- Uncomment and modify to make available to the application a suitable logging framework.
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>logging-commons-impl</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>

        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
            <version>1.1.1</version>
        </dependency>
-->
…
    </dependencies>
…
    <profiles>
        <profile>
            <id>bundles</id>
            <activation><activeByDefault>true</activeByDefault></activation>

<!-- Add dependencies to your bundles like this one.
            <dependency>
                <groupId>${project.groupId}</groupId>
                <artifactId>some-osgi-bundle</artifactId>
                <version>${project.version}</version>

                Remove or edit the classifier to match the particulars:
                <classifier>bundle</classifier>

                The <scope/> and <optional/> restrictions are required:
                <scope>provided</scope>
                <optional>true</optional>
            </dependency>
-->
        </profile>
…
    </profiles>
…
    <build>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>

        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

                <configuration>
                    <profiles><profile>bundles</profile></profiles>
                </configuration>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>
…
        </plugins>
    </build>
</project>
```

The above POM and a sample application level properties file are generated by the `fluidity-standalone-osgi` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-standalone-osgi\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

The produced Java archive can then be invoked like so:
```
$ java -jar ${project artifact}
```

See the [[OSGi Applications|User Guide - Applications#fluid-tools-applications_osgi-applications]] section for more details.

#### Executable Web Application Module ####
The [[Standalone WAR Plugin|User Guide - Composition#fluid-tools-composition_build-time_maven-plugins_standalone-war-plugin]] can generate executable web application archives. When such a web application is started from the command line, a simple Jetty server is started and the application archive, and any other WAR file specified in the command line, are deployed as web applications. If the `-http <integer>` command line parameter is specified, the embedded server will start listening on the specified port.

The basic POM for an executable WAR project follows this pattern:
```
<project …>
…
    <dependencies>

        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>servlet-api</artifactId>
            <version>2.4</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>${fluidity.public.groupId}</groupId>
            <artifactId>fluid-tools-web-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>
…
    </dependencies>
…
    <build>
        <plugins>

            <plugin>
                <groupId>${fluidity.plugin.groupId}</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>


            <plugin>
                <groupId>${fluidity.plugin.groupId}</groupId>
                <artifactId>standalone-war-maven-plugin</artifactId>
                <version>${fluid.tools.version}</version>

<!-- Uncomment to make execution-only WAR; trims some off the WAR size
                <configuration>
                    <commandLineOnly>true</commandLineOnly>
                </configuration>
-->

                <executions>
                    <execution>
                        <goals><goal>standalone</goal></goals>
                    </execution>
                </executions>

                <dependencies>

                    <dependency>
                        <groupId>${fluidity.deployment.groupId}</groupId>
                        <artifactId>war-bootstrap-jetty-impl</artifactId>
                        <version>${fluid.tools.version}</version>

<!-- Uncomment to remove support for JSP and trim about 3 MB off the WAR size
                        <exclusions>
                            <exclusion>
                                <groupId>org.mortbay.jetty</groupId>
                                <artifactId>jsp-2.1-glassfish</artifactId>
                            </exclusion>
                        </exclusions>
-->
                    </dependency>

<!-- Uncomment and modify to make available to the application a suitable logging framework.
                    <dependency>
                        <groupId>${fluidity.features.groupId}</groupId>
                        <artifactId>logging-commons-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>

                    <dependency>
                        <groupId>commons-logging</groupId>
                        <artifactId>commons-logging</artifactId>
                        <version>1.1.1</version>
                    </dependency>
-->
                </dependencies>
            </plugin>
…
        </plugins>
    </build>
</project>
```

The above POM and the accompanying sample application are generated by the `fluidity-standalone-war` archetype as shown below, with the `${…}` placeholders appropriately substituted:
```
$ mvn archetype:generate\
      "-DprojectName=${project name}"\
      -DgroupId=${project group ID}\
      -DartifactId=${project artifact ID}\
      -Dversion=${project version}\
      -DarchetypeGroupId=org.fluidity.platform.archetypes\
      -DarchetypeArtifactId=fluidity-standalone-war\
      -DarchetypeVersion=${fluid.tools.version}\
      -DinteractiveMode=false
```

The produced Java archive can then be invoked like so (despite the fact the artifact is a WAR file):
```
$ java -jar ${project artifact}
```

## Run Time ##
The run-time component of Fluid Tools consists primarily of a hierarchy of dependency injection containers, and some utilities that are used throughout Fluid Tools and have been made available to you, too.

You interact with the dependency injection containers mainly by implementing _components_.

**Warning**: some code examples in these sections make use of closures; please read our [[introduction to closures|User Guide - Overview#overview_coding-practices_closures]] before inspecting these examples.

### Implementing Components ###
Components are objects managed by a dependency injection container. The component's class is bound to some component interface (in the case of an _[[old school|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_old-school-components]]_ components, these two concepts are represented by the same Java class) and registered in some dependency injection container.

##### Sample Component Interface #####
In many examples below, we are going to need a sample component interface. In most cases, this simple Java interface will suffice:
```
public interface MyComponent {
    …
}
```

#### Component Interface and Implementation ####
To make implementation hiding and [dependency inversion](http://www.objectmentor.com/resources/articles/dip.pdf) possible, always separate the component's interface, a normally `public` Java interface, from its implementation, a normally package private `final` class, no matter how insignificant the component seems to be. (If in an essentially unconstrained environment "too many" classes seem like a problem to you, it's probably time to learn to use a good [IDE](http://www.jetbrains.com/idea/).)

##### Pure Component Implementation #####
In most cases, the component's interface is a public Java interface while the component itself is simply a `@Component` annotated class. As a best practice, this class
  * is _package private_ to make it difficult to use directly, bypassing the container,
  * is `final` to prevent unintended [inheritance](http://c2.com/cgi/wiki?ImplementationInheritanceIsEvil), and
  * has _one_ single, or `@Inject` annotated, _constructor_ that is, at most, _package private_ to allow instantiation by test cases.

With the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section, a regular component implementation would look like this:
```
import org.fluidity.composition.Component;
…
@Component
final class MyComponentImpl implements MyComponent {

    private final …;

    MyComponentImpl(…) {
        this.… = …;
    }

    …
}
```

##### Component Hierarchy #####
Since Fluid Tools makes component creation so cheap, there really is little reason to make a design short-cut and use class inheritance where it is not _strictly_ appropriate. In the remaining small set of cases where class inheritance is still desirable, the previous section remains applicable to the component classes themselves but their super class should
  * be `abstract`,
  * _not_ be annotated with `@Component`, and
  * have its methods be either `final` or `abstract` to observe the [Open-Closed Principle](http://www.objectmentor.com/resources/articles/ocp.pdf).

With the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section, a component subclass would look like this:
```
import org.fluidity.composition.Component;
…
@Component
final class MyComponentImpl extends SomeSuperClass implements MyComponent {

    private final …;

    MyComponentImpl(…) {
        this.… = …;
    }

    protected void someCustomAction(…) {
        …
    }

    …
}
```

The super class `SomeSuperClass` would look like this:
```
public abstract class SomeSuperClass {

    protected final void someUtilityMethod(…) {
        …
    }

    protected abstract void someCustomAction(…);
}
```

##### Annotated Component Super Class #####
If the super class implements component interfaces, the super class must be annotated with `@Component` with its `automatic` parameter set to `false`.

Using the sample code from the [[Component Hierarchy|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_component-interface-and-implementation_component-hierarchy]] section, the super class annotation below will cause its subclass components to be bound, in addition to whatever they specify, to its component interface, `SomeComponent`:
```
import org.fluidity.composition.Component;
…
@Component(automatic = false)
public abstract class SomeSuperClass implements SomeComponent {

    protected final void someUtilityMethod(…) {
        …
    }

    protected abstract void someCustomAction(…);
}
```

#### Multiple Interfaces ####
If the component class implements multiple interfaces, the simple `@Component` annotation _might_ not be enough. The possible cases are as follows, from the more frequent to the more involved cases:
  * If the component class directly implements multiple interfaces and _all_ are component interfaces, use a simple `@Component` annotation:
```
@Component
final class MyComponentImpl implements MyComponent1, MyComponent2 {
    …
}
```
  * If the component class directly implements multiple interfaces and _not all_ are component interfaces, list the component interfaces in the `api` parameter of the `@Component` annotation:
```
@Component(api = { MyComponent1.class, MyComponent2.class })
final class MyComponentImpl implements MyComponent1, MyComponent2, SomeMarker {
    …
}
```
  * If the component class implements no interface but extends a super class that implements multiple interfaces, each of which is a component interface, use a simple `@Component` annotation on the component class and one in the super class:
```
@Component(automatic = false)
abstract class MySuperComponent implements MyComponent1, MyComponent2 {
    …
}
```
```
@Component
final class MyComponentImpl extends MySuperComponent {
    …
}
```
  * If the component class implements no interface but extends a super class that implements multiple interfaces, some of which are _not_ component interfaces, use a simple `@Component` annotation on the component class, and one on the super class with its `api` parameter listing the component interfaces:
```
@Component(automatic = false, api = { MyComponent1.class, MyComponent2.class })
abstract class MySuperComponent implements MyComponent1, MyComponent2, SomeMarker {
    …
}
```
```
@Component
final class MyComponentImpl extends MySuperComponent {
    …
}
```
  * If the component class implements some component interface(s) and extends a super class that implements some component interface(s), use the `api` parameter of the `@Component` annotation on the component class listing its component interfaces _and_ its superclass, and if the super class implements any non-component interface, use the `api` parameter of its `@Component` annotation to list the component interfaces:
```
@Component(automatic = false, api = MyComponent3.class)
abstract class MySuperComponent implements MyComponent3, SomeMarker {
    …
}
```
```
@Component(api = { MyComponent1.class, MyComponent2.class, MySuperComponent.class })
final class MyComponentImpl extends MySuperComponent implements MyComponent1, MyComponent2 {
    …
}
```

#### Multiple Constructors ####
Components may only have one single dependency injected constructor. When the component has multiple constructors, in some cases you must designate one to be used for dependency injection. The possible cases are as follows:
  * one constructor is annotated with `@Inject` among possibly multiple constructors at any level of visibility: that constructor will be dependency injected; otherwise
  * considering public and package private visibility levels:
    * no constructor found:
      * constructors at the next level of visibility will be considered, if any, or
      * the compiler generated private constructor will be used, if present;
    * one constructor is found: that one will be dependency injected;
    * two constructors are found but one has no parameters: the _other_ one will be dependency injected;
    * otherwise: an exception will be thrown.

#### Old School Components ####
Old school components are those that serve both as component interface and implementation; i.e., they have no separate component interface.

Such a component must be as visible as its component interface is supposed to be. Other than that, the recommendations in [[Component Interface and Implementation|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_component-interface-and-implementation]] apply.

Example of a regular old school component:
```
import org.fluidity.composition.Component;
…
@Component
public final class MyComponent {

    MyComponent(…) {
        …
    }

    …
}
```

If the old school component implements interfaces, the `@Component` annotation must specify in its `api` parameter the component class itself, otherwise by default the interfaces it implements will be assumed to be its component interfaces.

Example of a regular old school component that implement an interface:
```
import java.io.Serializable;
import org.fluidity.composition.Component;
…
@Component(api = MyComponent.class)
public final class MyComponent implements Serializable {

    MyComponent(…) {
        …
    }

    …
}
```

#### Stateful Components ####
Any component implementation annotated with `@Component` will have a single instance for each actual [[context|User Guide - Overview#overview_component-context]] within a container hierarchy, _unless_ the class is marked as `stateful` by the `@Component` annotation.

For example, with the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
import org.fluidity.composition.Component;
…
@Component(stateful = true)
final class MyComponentImpl implements MyComponent {

    private final long timestamp = System.currentTimeMillis();

    MyComponentImpl(…) {
        …
    }

    …
}
```

A stateful component will be instantiated for each dependency reference that it resolves.

#### Default Implementation ####
It is possible to offer an implementation of a component interface that will be used _only_ if no other implementation of the same component interface is found. Such _default implementation_ is an ordinary component but with the `fallback` parameter of its `@Component` annotation set to `true`.

With the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section, consider these two implementations of the `MyComponent` interface:
```
import org.fluidity.composition.Component;
…
@Component(fallback = true)
final class MyComponentDefaultImpl implements MyComponent {

    MyComponentDefaultImpl(…) {
        …
    }

    …
}
```
```
import org.fluidity.composition.Component;
…
@Component
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(…) {
        …
    }

    …
}
```

Assuming that both the `MyComponent` interface and the `MyComponentDefaultImpl` component are available to the host application, if at run time:
  * `MyComponentImpl` _is_ also available to the host application, dependencies to the `MyComponent` interface will resolve to `MyComponentImpl`;
  * `MyComponentImpl` is _not_ available, `MyComponent` dependencies will resolve to `MyComponentDefaultImpl`.

Currently there is no support for a more layered fallback configuration.

#### Boundary Components ####
Some applications must use classes that are instantiated externally to the application. When these objects are also entry points to the application, they must trigger the population of the application's dependency injection containers.

Triggering the population of the dependency injection containers is a simple matter of accessing one of those containers. There are two ways in general to do that, which are, in order of preference:
  * extend `org.fluidity.composition.BoundaryComponent`:
```
import org.fluidity.composition.BoundaryComponent;
import org.fluidity.composition.Inject;

public final class EntryPoint extends BoundaryComponent {

    @Inject
    private EntryPoint.Logic delegate;

    …

    @Component
    private static class Logic {
        …
    }
}
```
  * explicitly access a container in the constructors:
```
import org.fluidity.composition.Containers;
import org.fluidity.composition.Inject;

public final class EntryPoint extends … {

    @Inject
    private EntryPoint.Logic delegate;

    public EntryPoint() {
        Containers.global(getClass().getClassLoader()).initialize(this);
    }

    …

    @Component
    private static class Logic {
        …
    }
}
```

Alternatively, extend a class that does either of the above.

In all of these cases, it is assumed that the class is _required_ to have a constructor with a fixed signature and thus it cannot have its dependencies injected through that constructor. In both cases above – explicitly in the second case while implicitly by the super class in the first –, a call is made to the `initialize()` method of some container, causing all `@Inject` annotated non-`final` and `null` valued fields of the object passed to the call to be resolved by the invoked container.

The call to the static `Containers.global(…)` method will make such boundary components complicated to unit test, therefore it is advisable to implement their actual business logic in a `@Component` annotated component that they delegate all relevant calls to, and get an instance of that delegate injected as exemplified in the above code snippets by a reference to `EntryPoint.Logic`.

### Dependencies ###
Components may need, or _depend on_, other components to do some work for them. The primary job of a dependency injector container is to pass these other components to the one that depends on them.

In general, there are many ways in which dependency injection containers can be informed about component dependencies. There are also many ways in which the container can pass dependencies to a component.

Fluid Tools aims to be transparent and unambiguous, and to uphold key object-oriented characteristics such as encapsulation. Transparency prohibits the use of explicit container configuration, be it external files or programmatic population, while the presence of setter methods breaks encapsulation.

What remains is _constructor injection_ in most cases, and controlled _field injection_ in cases where constructor injection is not available.

In the below examples, `SomeDependency*` are dependency injected components just like `SomeComponent` is.

#### Constructor Injection ####
With constructor injection, a component informs its managing container about the component's dependencies by listing them as the parameters of its constructor. Constructor injection is the preferred mechanism to declare and receive dependencies as it upholds the implicit expectation of constructors that once they complete, the constructed object is ready for use.

For example, `SomeComponent` below declares dependency on two other components, `SomeDependency1` and `SomeDependency2` using its constructor:
```
import org.fluidity.composition.Component;

@Component
final class SomeComponent {

    SomeComponent(final SomeDependency1 dependency1, final SomeDependency2 dependency2) {
        …
    }

    …
}
```

#### Field Injection ####
With field injection, a component marks as injectable its fields intended to store a reference to some dependency. Because the component must explicitly mark its fields for injection, and because the list or even existence of these fields need not be advertised by the component class, the container assigning these fields does not break encapsulation as setter methods would.

For example, `SomeComponent` below declares dependency on two other components, `SomeDependency1` and `SomeDependency2` using annotated fields:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.Inject;

@Component
final class SomeComponent {

    @Inject
    private SomeDependency1 dependency1;

    @Inject
    private SomeDependency2 dependency2;

    …
}
```

Although field injection may seem simpler, its use is discouraged against except when constructor injection is not possible, because with constructor injection your test cases that directly instantiate the component will not compile if the list of dependencies change, whereas with field injection, changes in the dependency list of the component will, in the best case, cause run-time errors instead.

#### Optional Dependencies ####
Dependencies of a component are, by default, mandatory in that failure on the part of the container to resolve a dependency reference to an actual component object will result in an exception thrown and, consequently, in a refusal to instantiate the component whose dependency could not be satisfied.

In some cases, however, the component is _designed_ to function even if some of its dependencies cannot be satisfied. Such dependencies are called _optional_ dependencies and they are declared to be optional simply by the presence of the `@Optional` annotation at the dependency reference.

When the container fails to satisfy an optional dependency, it will simply pass `null` as its value.

For a contrived example that shows both field injection and constructor injection with optional dependencies, consider the following component:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.Inject;
import org.fluidity.composition.Optional;

@Component
final class SomeComponent {

    @Inject
    @Optional
    private SomeDependency1 dependency1;

    SomeComponent(final @Optional SomeDependency2 dependency2) {
        …
    }

    …
}
```

### Depending on a Container ###
A component depending on a container simply means that the component declares a [[dependency|User Guide - Composition#fluid-tools-composition_run-time_dependencies]] on `ComponentContainer`, which is the component interface of a dependency injection container in Fluid Tools. Although considered an [anti-pattern](http://www.devtrends.co.uk/blog/how-not-to-do-dependency-injection-the-static-or-singleton-container) to depend on a container, what is actually discouraged are:
  * explicitly getting out of a container components that were placed in it _elsewhere_, and
  * dependence on _[less stable](http://www.objectmentor.com/resources/articles/stability.pdf)_ abstractions.

A dependency injection container is more than a simple repository of components; e.g., a container is also a _factory_ of components and child containers. Even though unit testing code that uses an object factory is more involved than testing dependency injected components, sometimes the benefits outweigh the costs.

Note that due to design constraints, using the a container _in the constructor_ for anything else than creating child containers is prohibited in Fluid Tools and will cause a run-time exception when attempted. Therefore, as shown in the below example, you must stash away the received container and use it outside the constructor.

The basic pattern of depending on a container looks so:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;

@Component
final class SomeComponent {

    private final ComponentContainer container;
    …

    SomeComponent(final ComponentContainer container, …) {
        this.container = container;
        …
    }

    …
}
```

#### Local Containers ####
As opposed to the globally visible containers and the global components they are automatically populated with, a local container is used to _manually_ add components into.

In examples concerning local containers, `LocalComponent` represents a component that is _not_ bound automatically in a global container:
```
interface LocalComponent {
    …
}
```
```
import org.fluidity.composition.Component;

@Component(automatic = false)
final LocalComponentImpl implements LocalComponent {
    …
}
```

Such a local dependency _class_ should not be less [stable](http://www.objectmentor.com/resources/articles/stability.pdf) than the component that explicitly refers to it.

The basic pattern of adding a local component and instantiating with it another is as follows:
```
public interface MyComponent {

    void doSomething();
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;

@Component
final class MyComponentImpl implements MyComponent {

    private final ComponentContainer container;

    MyComponentImpl(final ComponentContainer container) {
        this.container = container;
    }

    public void doSomething(…) {
        final RootComponent root = container.instantiate(RootComponent.class, new ComponentContainer.Bindings() {
            public void bindComponents(ComponentContainer.Registry registry) {
                registry.bindComponent(LocalComponentImpl.class);
                …
            }
        });

        …
    }

    …

    @Component(automatic = false)
    private static class RootComponent {

        RootComponent(final LocalComponent dependency, …) {
            …
        }

        …
    }
}
```

#### Regular Local Containers ####
Containers form a hierarchy, where a container may have a parent that it delegates component resolution to upon failure to resolve a component internally. By default, container resolution is delegated only upward in the container hierarchy; that is, when a container delegates component resolution to its parent, further component resolutions will, by default, _not_ be attempted in the original container, but in the parent and its parent, up the hierarchy.

Regular local containers implement this default delegation mode, i.e., upward only.

The way to implicitly create and use an regular local container, as shown above in the [[Local Containers|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_local-containers]] section, is as follows:
```
final RootComponent root = container.instantiate(RootComponent.class, new ComponentContainer.Bindings() { … });
```

Alternatively, you can explicitly create the local container and use it later like so:
```
final ComponentContainer local = container.makeChildContainer(new ComponentContainer.Bindings() { … });
…
final RootComponent root = local.instantiate(RootComponent.class);
```

#### Domain Containers ####
As opposed to regular local containers, when a domain container delegates to its parent, the parent remembers the original domain container and will, upon failure to resolve some dependency, attempt to perform the resolution in the original domain container and only upon _its_ failure will the parent attempt to delegate the resolution further up the container hierarchy.

In other words, the same parent container may return different instances of a supposedly singleton component depending on which domain container delegated its resolution to that parent container.

Due to this behavior, use of domain containers is restricted only to cases where components in the application's global containers are only resolved through domain containers and components resolved from different domain containers created by the same parent never interact, be it directly or indirectly.

The way to create and use a domain container, as opposed to what is shown above in the [[Regular Local Containers|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_regular-local-containers]] section, is as follows:
```
final ComponentContainer child = container.makeDomainContainer(new ComponentContainer.Bindings() { … });
…
final RootComponent root = child.instantiate(RootComponent.class);
```

#### Dependency Graph Traversal ####
The dependencies between components form a graph, with components as its nodes and dependencies between components as its edges. A dependency injection container operates on this graph and performs two basic operations thereon:
  1. Dependency _resolution_: the process of discovering and following the edges of a graph starting at a node;
  1. Dependency _injection_: the process of backtracking the discovered graph's edges and instantiating the components at the nodes.

Fluid Tools separates these two and allows a component to observe these processes in the form of events.

Dependency resolution without injection fires the following events:
  * following a dependency, or _descending_;
  * backtracking a dependency, or _ascending_;
  * resolving a dependency, or determining the actual class that will satisfy the dependency;
  * detecting a circular dependency, which is automatically handled by injecting a [[proxy|User Guide - Foundation#fluid-tools-foundation_utilities_lazy-loading_lazy-dependency-injection_injecting-a-lazy-loading-proxy]] in place of the first [[interface dependency|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_component-interface-and-implementation]], if present, during ascent.

Dependency injection fires, in addition to the above, the following event:
  * instantiating a component.

In order to observe these events, the component needs to supply an observer to the container it received:
```
final ComponentContainer container = …;

final ObservedContainer observed = container.observe(new ComponentContainer.Observer() {
    …;
});

// observing dependency resolution only
observed.resolveComponent(MyComponent.class);

// observing both dependency resolution and injection
final MyComponent component = observed.getComponent(MyComponent.class);
```

### Implementing Component Groups ###
As mentioned in the section on [[Component Groups|User Guide - Overview#overview_component-groups]], a component group interface is _expected_ to have multiple implementations.

A component group interface is created either by annotating the common interface or super class of the members of the group, or, in case that interface or super class cannot be modified, the members themselves, with `@ComponentGroup`. The code snippet in the [[Component Groups|User Guide - Overview#overview_component-groups]] section shows an example of the first case, `ImageFilter`.

To get an instance of all member components of a component group injected as a dependency, the component should simply depend on an array with the component group as its component type, and annotate that reference with `@ComponentGroup`, as shown in the same code snippets.

The component instances in the array will be listed in instantiation order; that is, the first item will be the one that was instantiated first. When determining the instantiation order, the following cases apply:
  * inter-dependencies among the member components will affect the instantiation order, and thus their relative order in the injected array;
  * independent instances are instantiated in the order they were discovered, which for instances coming from different archives is _expected_ to correspond to the order in which those archives were listed as Maven dependencies for the application being executed;
  * instances that themselves depend on the component group array will be instantiated last as the array must be created before these self-referencing instances can be.

If no component has been found in a component group, the group dependency resolves to `null` and, unless the dependency has been marked [[optional|User Guide - Composition#fluid-tools-composition_run-time_dependencies_optional-dependencies]], will result in an exception and a refusal to instantiate the referring component.

#### Component Group Members ####
A class that implements a component group interface is an ordinary component that is bound to its own class as its component interface. Annotating the class with `@Component` overrides that and allows the class to have a component interface that is not its own class.

Regardless, the component group member instance returned in `@ComponentGroup` annotated arrays will have the same singleton characteristics as all other components have, as described in the [[Component Context|User Guide - Overview#overview_component-context]] and the [[Stateful Components|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_stateful-components]] sections.

### Working with Component Contexts ###
A component context is computed from the ordered group of Java annotations found along the dependency path to some component that the component [[declares to accept|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]] as context. The context is used to identify the component instance injected to satisfy the corresponding dependency reference, and it is also passed to that component instance through a `org.fluidity.composition.ComponentContext` dependency that it normally declares.

#### Context Annotations ####
For example, the following could be a context annotation. All that is required is for the annotation to have run-time retention:
```
@Retention(RetentionPolicy.RUNTIME)
public @interface SomeContext {

    String value();
}
```

#### Consuming Context ####
The set of annotation types accepted as context by a component is specified by the `@Component.Context` annotation on the component class. The actual annotation instances are made available to the component in the form of a `ComponentContext` [[dependency|User Guide - Composition#fluid-tools-composition_run-time_dependencies]].

For example, with the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section, an implementation that accepts `SomeContext` defined in the [[Context Annotations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]] section looks so:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;

@Component
@Component.Context(SomeContext.class)
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(final ComponentContext context) {
        …
    }

    …
}
```

The supplied `ComponentContext` object can be used to access instances, if any, of the accepted annotation types on the dependency path leading to the component.
  * If the annotation is optional:
```
if (context.defines(SomeContext.class) {
    final SomeContext annotation = context.annotations(SomeContext.class)[0];
}
```
  * If the annotation is mandatory:
```
final SomeContext annotation = context.annotation(SomeContext.class, MyComponentImpl.class);
```

#### Providing Context ####
Context annotations may be present in the following places, in order of precedence:
  * a dependency injected field of a component or constructor parameter of a component, or
  * a dependency injected constructor or method of a component, or
  * the component class itself with dependency injected constructor, methods, or fields.

For example:
```
import org.fluidity.composition.Component;

@Component
final class RootComponent1 {

    RootComponent1(final @SomeContext("context 1") MyComponent dependency) {
        …
    }

    …
}
```
```
import org.fluidity.composition.Component;

@Component
final class RootComponent2 {

    RootComponent2(final @SomeContext("context 2") MyComponent dependency) {
        …
    }

    …
}
```

In the above example, `RootComponent1` and `RootComponent2` are components that annotate their respective dependency on `MyComponent` with different values for the `@SomeContext` annotation.

As a result, the two root components will receive two distinct instances of the `MyComponentImpl` class, defined in the [[Consuming Context|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]] section, which will have received the two different values for the `@SomeContext` annotation, respectively.

#### Multiple Annotation Instances ####
Since an annotation can be specified in [[multiple locations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_providing-context]], it is possible for a component to [[receive|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]] multiple instances of the same annotation in its component context.

To control what instances of a context annotation is passed to components accepting that annotation, the annotation itself can be configured like so, based on the annotation defined in [[Context Annotations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]]):
```
import org.fluidity.composition.Component;

@Retention(RetentionPolicy.RUNTIME)
@Component.Context(collect = …)
public @interface SomeContext {

    String value();
}
```

The `collect` parameter of the `@Component.Context` annotation accepts a value of the `Component.Context.Collection` enumeration, which controls how multiple occurrences of the context annotation so configured are handled by Fluid Tools.

See the Java documentation of `Component.Context.Collection` for more details.

#### Intermediate Components ####
Having a separate instance of a context dependent component for each unique context found in the various dependency paths of the component leads to an important consequence that may not be immediately obvious.

To illustrate that consequence, consider the following example, with `SomeContext` defined in the [[Context Annotations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]] section and `MyComponentImpl` defined in the [[Consuming Context|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]] section:
```
import org.fluidity.composition.Component;

@Component
final class RootComponent1 {

    RootComponent1(final @SomeContext("context 1") IntermediateComponent dependency) [
        …
    }
}
```
```
import org.fluidity.composition.Component;

@Component
final class RootComponent2 {

    RootComponent2(final @SomeContext("context 2") IntermediateComponent dependency) [
        …
    }
}
```
```
import org.fluidity.composition.Component;

@Component
final class IntermediateComponent {

    IntermediateComponent(final MyComponent dependency) {
        …
    }
}
```

In the example above, since `MyComponentImpl` accepts the `SomeContext` annotation, it is _expected_ to have two instances created for the two root components above, one for each `SomeContext` annotation with a different `value`, while `IntermediateComponent` may naively be expected to be a _singleton_, since it does not accept any annotation as context.

However, in order for the two `MyComponentImp` components to _each_ have a host component to be injected into as dependency, there _have_ to be two instances of `IntermediateComponent` created as well, one for each instance of `SomeContext` with a different `value`.

The general rule can be stated as follows:
> Any component that lies between the provision and consumption of some context annotation will be implicitly dependent on that context annotation and will behave as though it was a context dependent component in respect to that annotation.

In other words, components that are expected to be singletons, for instance to share state with other components, may suddenly become non-singletons when they happen to lie in the dependency path of a context dependent component between the definition and consumption of its context.

If this is unexpected behavior in some particular case, the solution is simple:
  * bring the context annotations closer to the context dependent component, or if that is not possible,
  * factor out part of the intermediate component that must remain singleton into a new component that has no dependency on anything – _especially_ on a context dependent component –, thus moving it out of the dependency path of any context dependent component.

#### Ignoring Contexts ####
A component can make all instances of some context annotation in its instantiation path ignored by its dependencies. However, context annotations provided by the component itself will _not_ be ignored.

For example, using the `SomeContext` defined in the [[Context Annotations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]] section and `MyComponentImpl` defined in the [[Consuming Context|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]] section:
```
import org.fluidity.composition.Component;

@Component
@Component.Context(ignore = SomeContext.class)
final class IntermediaryComponent {

  IntermediaryComponent(final @SomeContext("context") MyComponent dependency) {
    …
  }
}
```

Here, `IntermediaryComponent` makes its `MyComponent` dependency _not_ depend on any `SomeContext` annotation that may lie in `IntermediaryComponent`'s instantiation path but it _will_ depend on the one provided in the example itself.

### Accessing the Dependency Reference ###
One context annotation that is computed automatically by Fluid Tools is `Component.Reference`, which gives any component that accepts it as a context the full generic type of the dependency reference the component was instantiated to satisfy.

Since `Component.Reference` is a [[context annotation|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]], a dedicated component instance will be created for each different value of that annotation used in the application to refer to that component, thus the context is free to adjust its behavior to the specific annotation value it received.

The following sections discuss the different uses of this context annotation.

#### Multiple Component Interfaces ####
If a component is bound to multiple interfaces and accepts the `Component.Reference` context annotation, it can be used by the component to determine which of its component interfaces it was referenced as.
```
public interface Typed {

    Class<?> type();
}
```
```
public interface MyComponent1 extends Typed { … }
```
```
public interface MyComponent2 extends Typed { … }
```
```
import org.fluidity.composition.Component;

@Component
@Component.Context(Component.Reference.class)
final MyComponentImpl implements MyComponent1, MyComponent2 {

    private final Class<?> type;
    …

    MyComponentImpl(final ComponentContext context, …) {
        final Component.Reference reference = context.annotation(Component.Reference.class, MyComponentImpl.class);
        this.type = (Class<?>) reference.type();
        …
    }

    public Class<?> type() {
        return type;
    }

    …
}
```

With the above component implementation of the `MyComponent1` and `MyComponent2` interfaces, the following `RootComponent` will receive two separate instances of `MyComponentImpl`, and the assertions in its constructor will pass:
```
import org.fluidity.composition.Component;

@Component
final class RootComponent {

    RootComponent(final MyComponent1 dependency1, final MyComponent2 dependency2) {
        assert dependency1.type() == MyComponent1.class : dependency1.type();
        assert dependency2.type() == MyComponent2.class : dependency2.type();
    }
}
```

#### Parameterized Component Interface ####
The `Component.Reference` context annotation allows a component with a parameterized interface to access the type parameters of the particular dependency reference it was instantiated to satisfy.

To see some examples, let us define the parameterized component interface, `MyComponent<T>`, some arbitrary interface, `DynamicType`, which needs _not_ be visible to `MyComponent`, and a root component `RootComponent`, like so:
```
public interface MyComponent<T> {

    Class<T> type();
}
```
```
interface DynamicType {
    …
}
```
```
import org.fluidity.composition.Component;

@Component
final class RootComponent {

    RootComponent(final MyComponent<DynamicType> dependency) {
        assert dependency.type() == DynamicType.class : dependency.type();
    }
}
```

With the above definitions, the following cases, and their combination, are possible. In each case, the component's `type()` method will return `DynamicType.class`, and the assertion in `RootComponent`'s constructor will pass.

##### Component Reference #####
This implementation of the `MyComponent<T>` component interface uses the `Component.Reference` annotation to extract parameterized type information from the dependency reference that triggered its instantiation.
```
import org.fluidity.composition.Component;
import org.fluidity.foundation.Generics;

@Component
@Component.Context(Component.Reference.class)
final class MyComponentImpl<T> implements MyComponent<T> {

    public final Class<T> type;

    MyComponentImpl(final ComponentContext context) {
        final Component.Reference reference = context.annotation(Component.Reference.class, MyComponentImpl.class);
        this.type = (Class<T>) reference.parameter(0);
    }

    public Class<T> type() {
        return type();
    }
}
```

##### Parameterized Dependency #####
With this implementation of the `MyComponent<T>` component interface, Fluid Tool uses the `Component.Reference` annotation to determine the actual type of the dependency to inject to `MyComponentImpl<T>`.
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;

@Component
@Component.Context(Component.Reference.class)
final class MyComponentImpl<T> implements MyComponent<T> {

    public final Class<T> type;

    MyComponentImpl(final T dependency) {
        this.type = (Class<T>) dependency.getClass();
    }

    public Class<T> type() {
        return type();
    }
}
```

### Scoped Components ###
Components form a spectrum from global singletons in one extreme to [[separate instances|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_stateful-components]] for every dependency reference in the other. Between these two extremes, [[component contexts|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts]] offer a gradient for cases where component instances are associated with some static configuration, i.e., the context.

For cases where component instances are associated with some _dynamic_ configuration, _scoped components_ represent another gradient in the same spectrum.

A scoped component is simply a component that is associated with an instance of some designated _root component_ that defines the scope, and is automatically bound to the same container whenever that root component gets bound.

Obviously, this only makes any difference if the root component is not a global singleton. It can depend on a [[component context|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts]], it can be a [[stateful component|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_stateful-components]], or it can be scoped to another root component but, regardless of the case, it may _not_ be automatically bound to a global container. In other words, the `automatic` parameter of its `@Component` annotation must be `false` ot its `scope` parameter must be set.

Any number of components can be scoped to the same root component and since the root component can only be bound to a local container, using scoped components means some local container will be automatically populated with a set of scoped components. And since scopes can be [[nested|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_nesting-scopes]], scoped components thus add a dynamic aspect to the automatically populated container hierarchy.

#### Root Component ####
Any component can be a root component, as long as it is not [[automatically bound|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_local-containers]] to a global container. Normally, however, the root component depends on at least one of the components scoped thereto. Thus we get the basic pattern:
```
public interface MyRootComponent {
    …
}
```
```
public interface MyScopedComponent {
    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(automatic = false)
final class MyRootComponentImpl implements MyRootComponent {

    private final MyScopedComponent dependency;
    private final …;

    MyRootComponentImpl(final MyScopedComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class)
final class MyScopedComponentImpl implements MyScopedComponent {
    …
}
```

In cases where the root component is only used to define a scope for other components, the pattern takes this form:
```
public interface MyRootComponent {
    …
}
```
```
public interface MyScopedComponent {
    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(automatic = false)
final class MyRootComponentImpl implements MyRootComponent {
    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class)
final class MyScopedComponentImpl implements MyScopedComponent {

    private final MyRootComponent dependency;

    MyScopedComponentImpl(final MyRootComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class, stateful = true)
final class MyScopedComponentImpl implements MyScopedComponent {
    …
}
```

As shown in the example, this only makes sense when `MyScopedComponentImpl` is [[stateful|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_stateful-components]]. Otherwise `MyScopedComponent` should simply be the root component of its scope.

#### Root Component Instances ####
Since the root component itself is not automatically bound to global containers, it has to be bound in some other way to get instantiated by the application:
  * automatically by a [[component factory|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]],
  * manually by another component using a [[local container|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_regular-local-containers]].

In the second case, the other component is effectively the factory for the root component, which means that the second case is a generalization of the first, and thus it makes little sense to consider the combination of the two cases.

In the next sections we discuss the two approaches, starting with the last.

##### Root Component Instantiation #####
Assuming the component interfaces and implementations defined in the [[Root Component|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_root-component]] section, instantiating the root component by some other component normally takes the following form:
```
import org.fluidity.composition.Component;
…
@Component
final SomeComponent {

    private final ComponentContainer container;

    SomeComponent(final ComponentContainer container) {
        this.container = container;
    }

    public void doSomething() {

        // This call will trigger automatic binding of all components scoped to MyRootComponent.
        final MyRootComponent root = container.instantiate(MyRootComponent.class, …);
        …
    }
}
```

When the root component is only used to define the scope, the same takes this form instead:
```
import org.fluidity.composition.Component;
…
@Component
final SomeComponent {

    private final OpenContainer container;

    SomeComponent(final ComponentContainer container) {
        this.container = container.makeChildContainer(new ComponentContainer.Bindings() {
            public void bindComponents(final ComponentContainer.Registry registry) {

                // This call will trigger automatic binding of all components scoped to MyRootComponent.
                registry.bindComponent(MyRootComponent.class);
            }
        });
    }

    public void doSomething() {
        final MyScopedComponent scoped = container.getComponent(MyScopedComponent.class);

        …
    }
}
```

In both cases, the `ComponentContainer.instantiate(…)` method internally creates a new local container in which the root component will be bound, resulting in all components scoped thereto being bound to that same local container, thus not polluting whatever container `SomeComponent` may come from.

##### Root Component Factory #####
Using a context dependent or stateful `ComponentFactory` for the root component allows that root component to be globally visible and yet have other components scoped to the components it creates, as long as the root component implementation is itself scoped to the root component interface.

For example, with the component interfaces and implementations defined in the [[Root Component|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_root-component]] section, the stateful case follows this pattern:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class)   // scope the root component to its own interface
final class MyRootComponentImpl implements MyRootComponent {

    private final MyScopedComponent dependency;
    private final …;

    MyRootComponentImpl(final MyScopedComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyRootComponent.class, stateful = true)
final class MyRootComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {
        dependencies.discover(MyScopedComponentImpl.class);

        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                …

                // Because MyScopedComponentImpl is scoped to its own component interface, MyRootComponent,
                // this call will trigger automatic binding of all other components scoped to MyRootComponent.
                registry.bindComponent(MyScopedComponentImpl.class);
            }
        };
    }
}
```

With the above setup, any dependency reference to `MyRootComponent` will be resolved with a new instance of `MyRootComponentImpl` and `MyScopedComponentImpl` supplied thereto, and since a component factory is always invoked with a new local container, both the root component and all other components scoped thereto will be bound to that same local container, thus not polluting whatever container the factory may come from.

#### Nesting Scopes ####
Just as there are two ways to create [[root component instances|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_root-component-instances]], there are two ways to nest one scope in another:
  * automatically by a [[component factory|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]],
  * manually by another component using a [[local container|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_regular-local-containers]].

In the next sections we discuss the two approaches, in the listed order, and will use the following component interfaces to illustrate them:
```
public interface MyScopedComponent {
    …
}
```
```
public interface MyScopedRootComponent {
    …
}
```
```
public interface MyNestedScopedComponent {
    …
}
```

##### Nesting Scopes with a Component Factory #####
When scope nesting is implemented using a `ComponentFactory`, the factory itself is scoped to the outer scope, while the component it creates is the root of the nested scope, as described in the [[Root Component Factory|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_root-component-instances_root-component-factory]] section.

For example:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class)
final class MyScopedComponentImpl implements MyRootComponent {

    private final MyScopedRootComponent dependency; // depend, in the same scope, on the root component of the nested scope
    private final …;

    MyScopedComponentImpl(final MyScopedRootComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyScopedRootComponent.class, scope = MyRootComponent.class)    // scope the nested root factory to the outer scope
final class MyScopedRootComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {
        dependencies.discover(MyScopedRootComponentImpl.class);

        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                …

                // Because MyScopedRootComponentImpl is scoped to its own component interface, MyScopedRootComponent,
                // this call will trigger automatic binding of all other components scoped to MyScopedRootComponent.
                registry.bindComponent(MyScopedRootComponentImpl.class);
            }
        };
    }
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyScopedRootComponent.class)   // scope the nested root component itself to its own interface
final class MyScopedRootComponentImpl implements MyScopedRootComponent {

    private final MyNestedScopedComponent dependency;
    private final …;

    MyScopedRootComponentImpl(final MyNestedScopedComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```

##### Nesting Scopes with a Local Container #####
When scope nesting is implemented by a scoped component, the scopes are not connected by a common component. Instead, a scoped component uses a local container to instantiate the root component interface of another scope, as described in the [[Root Component Instantiation|User Guide - Composition#fluid-tools-composition_run-time_scoped-components_root-component-instances_root-component-instantiation]] section.

For example:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyRootComponent.class)
final class MyScopedComponentImpl implements MyRootComponent {

    private final ComponentContainer container;
    private final …;

    MyScopedComponentImpl(final ComponentContainer container, …) {
        this.container = container;
        this.… = …;
    }

    public void doSomething() {
        final MyScopedRootComponent dependency = container.instantiate(MyScopedRootComponent.class, …);

        …
    }
}
```
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContainer;
…
@Component(scope = MyScopedRootComponent.class)   // scope the nested root component itself to its own interface
final class MyScopedRootComponentImpl implements MyScopedRootComponent {

    private final MyNestedScopedComponent dependency;
    private final …;

    MyScopedRootComponentImpl(final MyNestedScopedComponent dependency, …) {
        this.dependency = dependency;
        this.… = …;
    }

    …
}
```

### Implementing Component Interceptors ###
Component interceptors intercept dependency injection to _replace_ a component before it is injected as a dependency.

In practice, a component interceptor is a class that implements the `org.fluidity.composition.spi.ComponentInterceptor` interface:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentInterceptor;

final class MyInterceptor implements ComponentInterceptor<…> {
    …
}
```

Even though _not_ `@Component` annotated, component interceptors, being members of the `ComponentInterceptor` [[component group|User Guide - Overview#overview_component-groups]], can have dependencies just like components do:

```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentInterceptor;

final class MyInterceptor implements ComponentInterceptor<…> {

    MyInterceptor(final SomeDependency dependency) {
        …
    }

    …
}
```

An interceptor for a given component dependency is configured by the [[context annotations|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_context-annotations]] in the dependency path of that component. Just like ordinary [[context dependent components|User Guide - Composition#fluid-tools-composition_run-time_working-with-component-contexts_consuming-context]], the interceptor must declare the context annotations it understands. Unlike context dependent components however, the interceptor itself does _not_ depend on the context. Rather, the context annotations are used by Fluid Tools to determine what interceptors to invoke for any given dependency, and optionally by the interceptors themselves to determine how to process the dependency they were invoked for.

Because the component whose dependencies are processed by interceptors do _not_ depend on the context used by those interceptors, context annotations that influence what interceptors are applied and what they do _must_ be marked _immediate_, which means that the out of all instances of these context annotation, only the ones present on the component itself, and the dependency injected field, constructor, method, and parameter, will be used to choose interceptors and to send thereto.

For example:
```
import org.fluidity.composition.Component;

@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.PARAMETER, ElementType.FIELD})
@Component.Context(collect = Component.Context.Collection.IMMEDIATE)
public @interface MyTrigger {
    …
}
```

The more specific you are in defining an trigger annotation, the fewer dependency references will trigger invocation of the corresponding interceptor. In the opposite end of the spectrum, interceptors that declare _no_ trigger annotation at all will be invoked for every single dependency reference encountered by the container that can see that interceptor.

With these considerations in mind, the annotation above, in addition to being marked _immediate_ as required, is and made applicable only to _parameters_ and _fields_, which means the only instance of this annotation that will trigger component interception is the one _directly_ annotating a dependency reference.

A component interceptor for the above trigger annotation would look like this, with `MyComponent` defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]]) section:
```
import org.fluidity.composition.Component;

@Component.Context(MyTrigger.class)
final class MyInterceptor implements ComponentInterceptor<MyComponent> {

    public Dependency intercept(final Type reference,
                                final ComponentContext context,
                                final Dependency<MyComponent> dependency) {
        assert reference == MyComponent.class : reference;
        final MyTrigger trigger = context.annotation(MyTrigger.class, MyInterceptor.class);
        …

        return new Dependency<MyComponent>() {
            public MyComponent create() {
                final MyComponent delegate = dependency.create();

                return …;
            }
        };
    }
}
```

Interceptors are invoked in _reverse_ order of the annotations that triggered their invocation; in other words, the _first_ interceptor invoked will be the one corresponding to the annotation encountered _last_, thus giving each a chance to process the dependency returned by the _next_ interceptor in the chain.

The uninstantiated component that an interceptor is called to process is encapsulated in a factory that can, on demand, dereference the component. The interceptor receives such a factory and must return such a factory _without_ dereferencing the component in the process. The received factory can be thrown away if the interceptor completely replaces the component or, if the interceptor implement delegation, dereferenced when the _returned_ factory is invoked.

The factory returned by the last interceptor – that is, the one corresponding to the _first_ annotation that triggered the invocation of an interceptor – will be called by Fluid Tools to instantiate the component just before it gets injected as dependency.

No interceptor will be invoked with a missing dependency and if an interceptor returns a `null` factory, no more interceptors will be invoked and the original dependency [[will not be satisfied|User Guide - Composition#fluid-tools-composition_run-time_dependencies_optional-dependencies]].

If the interceptor does not wish to process the dependency, it should simply return the factory that it received.

The interceptor receives the full generic type of the reference to the dependency it was invoked and can use that type information to determine the static type of the component represented by the factory. The dependency reference will _always_ be an interface and the component created by the returned factory _must_ implement that interface.

If, as in the above example, the interceptor resolves the type parameter of `ComponentInterceptor<T>`, then it will _only_ be invoked for a dependency reference that is compatible with that type.

For more details, see the Java documentation of the `org.fluidity.composition.spi.ComponentInterceptor` interface.

### Implementing Component Factories ###
A component factory can be used to customize the component instantiation process.

In practice, the component factory is a `@Component` annotated class that implements the `org.fluidity.composition.spi.ComponentFactory` interface:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {
    …
}
```

Since the factory _is_ a component, it can have [[dependencies|User Guide - Composition#fluid-tools-composition_run-time_dependencies]] just like other components do:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    MyComponentFactory(final SomeDependency dependency) {
        …
    }

    …
}
```

Due to a [[separation of dependency resolution from dependency injection|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_dependency-graph-traversal]], the factory participates in a two-step process:
  1. informs the invoking container about the dependencies of the component that _will_ be instantiated in the next step, and
  1. binds the component class or instance, as the case may be, to the component interface declared by the factory.

As the factory customizes a process internal to the dependency injection container, it must observe certain rules:
  * the container _must_ be informed about the dependencies of the component in the first step;
  * the factory _must not_ instantiate any component during the first step above;
  * the component instance, when created by the factory, is expected to be a new instance rather one cached from some previous invocation;
  * the factory is a singleton and _must not_ maintain state not meant for sharing across invocations.

The component can be instantiated either by the calling container or the factory itself. These two cases are discussed separately, using the same component class and its single global dependency that are based on the component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section:
```
@Component(automatic = false)
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(final GlobalDependency dependency, …) {
        …
    }

    …
}
```
```
@Component
final class GlobalDependency {
    …
}
```

As the above code snippets show, components instantiated with the help of a component factory must _not_ be automatically bound by Fluid Tools, hence the `automatic = false` parameter in the `@Component` annotation.

#### Container Instantiates the Component ####
If the factory delegates component instantiation to the invoking container:
  * In the first step of the instantiation process, the factory can simply ask the container to discover the component's dependencies as declared in its single dependency injectable constructor.
  * In the second step of the instantiation process, the factory binds the component _class_ and all of its dependencies that are not available in the invoking container, using the provided registry.

For example:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // step 1: informing the invoking container about dependencies
        dependencies.discover(MyComponentImpl.class);
        …

        // step 2: component instantiation by the container
        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                registry.bindComponent(MyComponentImpl.class);
                …
            }
        };
    }
}
```

#### Factory Instantiates the Component ####
Instantiating a component by the factory is more involved than letting the invoking container do it, therefore it is advisable to always delegate instantiation to the container whenever possible.

The cases when it is not possible for the container to instantiate the component include:
  * the component's constructor has parameters that are not component dependencies,
  * the component has some dependencies that are not managed by the container,
  * the component is imported from an external library and has more than one injectable constructor,
  * the component is instantiated by an external library, or
  * the component is provided externally and needs to be made context dependent
  * some combination of the foregoing.

These cases will be given separate examples that should, in addition to giving you a pattern to start with, demonstrate some key aspects of working with a component factory:
  * the strict observation required of the role of the various steps – e.g., no instantiation in the component resolution step;
  * even though context annotation propagation is not visible, that is performed by the various `resolve` methods of the `Resolver` and `Container` objects;
  * sometimes you need to use type reflection, which can make the factory implementation somewhat unwieldy;

If the factory instantiates the component class, the factory must do the followings:
  * In the first step of the instantiation process, the factory either
    * asks the container to discover the component's dependencies as declared in its single dependency injectable constructor,
    * asks the container to discover the component's dependencies as declared in a constructor provided by the factory, or
    * asks the container to resolve each dependency of the component, in turn.
  * In the second step of the instantiation process, the factory
    * instantiates the component using its dependencies discovered in the first step, and
    * binds the component _instance_ using the provided registry.

##### Non-Dependency Parameters #####
Consider the following component implementation instead of the one given in top of the [[Implementing Component Factories|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]] section:
```
@Component(automatic = false)
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(final GlobalDependency dependency, final String name, final String value) {
        …
    }

    …
}
```

The above component has some `String` parameters that are not container managed dependencies. With that component implementation, the component factory would look like this:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // step 1: informing the invoking container about dependencies
        final Constructor<?> constructor = dependencies.constructor(MyComponentImpl.class);
        final Dependency<?>[] parameters = dependencies.resolve(constructor);
        …

        // step 2: component instantiation by the factory
        return new Instance() {
            public void bind(final Registry registry) throws Exception {

                // make sure the assumptions implicit in the code below are not broken by changes to MyComponentImpl:
                if (false) {
                    new MyComponentImpl((GlobalDependency) null, (String) null, (String) null);
                }

                final String name = …;    // compute the value of the name parameter
                final String value = …;  // compute the value of the value parameter

                parameters[1] = dependencies.constant(name);
                parameters[2] = dependencies.constant(value);

                registry.bindInstance(constructor.newInstance(dependencies.instantiate(parameters)));
            }
        };
    }
}
```

##### Dependencies Not Managed by the Container #####
Consider the following component implementation instead of the one given in top of the [[Implementing Component Factories|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]] section:
```
@Component(automatic = false)
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(final LocalDependency local, final GlobalDependency global) {
        …
    }

    …
}
```
```
@Component(automatic = false)
final class LocalDependency {
    …
}
```

Here, `LocalDependency` is _not_ automatically bound and will not be available for `MyComponentImp` to depend on without help from the factory:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // step 1: informing the invoking container about dependencies
        final Container container = dependencies.local(MyComponentImpl.class, new Container.Bindings() {
            public void bindComponents(final Container.Registry registry) {
                registry.bindComponent(LocalDependency.class);
            }
        });

        final Constructor<?> constructor = dependencies.constructor(MyComponentImpl.class);
        final Dependency<?>[] parameters = container.resolve(constructor);
        …

        // step 2: component instantiation by the factory
        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                registry.bindInstance(constructor.newInstance(dependencies.instantiate(parameters)));
            }
        };
    }
}
```

##### Multiple Constructors #####
Consider the following component implementation instead of the one given in top of the [[Implementing Component Factories|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]] section:
```
@Component(automatic = false)
final class MyComponentImpl implements MyComponent {

    MyComponentImpl(final String name) {
        …
    }

    MyComponentImpl(final GlobalDependency dependency) {
        …
    }

    …
}
```

The above component has two constructors and neither is public or annotated with `@Inject`, hence the dependency injection container would not be able to decide which one to use. With that a component implementation, the component factory would look like this:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // make sure the assumptions implicit in the code below are not broken by changes to MyComponentImpl:
        if (false) {
            new MyComponentImpl((GlobalDependency) null);
        }

        // step 1: informing the invoking container about dependencies
        final Constructor<?> constructor = MyComponentImpl.class.getConstructor(GlobalDependency.class);
        final Dependency<?>[] parameters = dependencies.resolve(constructor);
        …

        // step 2: component instantiation by the factory
        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                registry.bindInstance(constructor.newInstance(dependencies.instantiate(parameters)));
            }
        };
    }
}
```

##### Instantiation by External Library #####
Assuming the static `ExternalLibrary.factoryMethod(…)` method produces `MyComponent` objects, the factory would look so:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // make sure the assumptions implicit in the code below are not broken by changes to ExternalLibrary:
        if (false) {
            ExternalLibrary.factoryMethod((GlobalDependency) null, …);
        }

        // step 1: informing the invoking container about dependencies
        final Method method = ExternalLibrary.class.getMethod("factoryMethod", GlobalDependency.class, …);
        final Dependency<?>[] parameters = dependencies.resolve(null, method);
        …

        // step 2: component instantiation by the factory
        return new Instance() {
            public void bind(final Registry registry) throws Exception {
                registry.bindInstance(method.invoke(null, dependencies.instantiate(parameters)));
            }
        };
    }
}
```

##### Context Adaptation #####
Context adaptation is needed when you are given a component that is configurable some way other than via component context, and you want to _make_ that component configurable via component context without touching its source code.

This is really a specific example of one ore more of the cases listed in the [[Factory Instantiates the Component|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories_factory-instantiates-the-component]] section that deserves more detailed exploration.

The native configuration mechanism of the component will fall into one or both of these two categories:
  * the component accepts configuration as _configuration object_;
  * the component falls into any of the categories listed in the [[Factory Instantiates the Component|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories_factory-instantiates-the-component]] section.

In the first case, you need a factory for the configuration object, which itself will fall to either or both of these categories; in the second, you will need a factory for the component; when both categories apply, you will need two component factories, one for the configuration object and one for the component itself.

Whichever the case, you will need a factory that can access and process component context. The basic pattern of such a component factory looks so:
```
@Retention(RetentionPolicy.RUNTIME)
public @interface SomeContext {
    …
}
```
```
…
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(api = MyComponent.class)
@Component.Context(SomeContext.class)
final class MyComponentFactory implements ComponentFactory {

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {

        // step 0: access and process the context
        final SomeContext some = context.annotation(SomeContext.class, MyComponentFactory.class);
        …

        // step 1: as given in previous examples
        …

        // step 2: as given in previous examples
        return new Instance() {
            …
        };
    }
}
```

For examples on the actual implementation of the component factory, see the relevant examples in previous sections of the [[Implementing Component Factories|User Guide - Composition#fluid-tools-composition_run-time_implementing-component-factories]] chapter.

#### Dynamic Factories ####
Normally, component factories are ordinary components that are bound automatically to a component interface they declare as part of their `@Component` annotation. In cases when that component interface is known only at run time, you need some other way to declare them for a particular instance of some factory. Such factories are called _dynamic_ factories:

The dynamic factory looks so:
```
import org.fluidity.composition.Component;
import org.fluidity.composition.ComponentContext;
import org.fluidity.composition.spi.ComponentFactory;

@Component(automatic = false)
final class MyDynamicFactory implements ComponentFactory {

    MyDynamicFactory(…) {
        …
    }

    public Instance resolve(final ComponentContext context, final Resolver dependencies) throws Exception {
        …
    }
}
```

Using a dynamic factory is only possible in a local container, as opposed to the automatically populated containers of the application, therefore the `@Component` annotation of the factory must set the `automatic` parameter to `false`; and because the factory is dynamic, the `api` parameter should be omitted from its `@Component` annotation.

When used, the factory is instantiated and configured to produce some particular component type before it is bound in a local container. Using the `MyComponent` component interface defined in the [[Sample Component Interface|User Guide - Composition#fluid-tools-composition_run-time_implementing-components_sample-component-interface]] section and the `RootComponent` defined in the [[Local Containers|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_local-containers]] section, the basic pattern of using a dynamic factory would look so, with a `LocalComponent` and `LocalComponentImpl` defined in the [[Local Containers|User Guide - Composition#fluid-tools-composition_run-time_depending-on-a-container_local-containers]] section to represent a component _not_ bound automatically:
```
// instantiate and configure the factory to produce LocalComponent components
final ComponentFactory factory = new MyDynamicFactory(…);

final RootComponent root = container.instantiate(RootComponent.class, new ComponentContainer.Bindings() {
    public void bindComponents(final ComponentContainer.Registry registry) {
        registry.bindFactory(factory, LocalComponentImpl.class);
        …
    }
});

…
```

[[Next Section|User Guide - Foundation]]
