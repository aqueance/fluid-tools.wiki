# Introduction

This tutorial has two parts.

In the first part, [[Hello World!|Getting-Started#hello-world]], we will take the simplest Java application there is and make a Fluid Tools version out of it.

In the second part, [[Composition|Getting-Started#composition]], we will introduce more and more undue complexity into the application we created in the first part to show you how Fluid Tools tackles those complexities.

From this point onward, we will assume you have JDK 6+ and Maven 3.1+ installed, and that you have working experience with both.

In particular, we assume you have no problem locating Java source files and Maven POM files in the file system as per [Maven conventions](http://books.sonatype.com/mvnref-book/reference/installation-sect-conventionConfiguration.html), editing such files with familiarity as to their content, and issuing Java and Maven commands in the command line to perform various tasks.

A key distinguishing feature of Fluid Tools is its approach to [[dependency injection|User Guide - Overview#dependency-injection]] and thus you are also expected to have working familiarity with that if you are to benefit from this tutorial.

## Conventions

Throughout this tutorial, we will issue commands that assume a Unix environment. If you work on a Windows computer, we assume you have [UnixUtils](http://unxutils.sourceforge.net/) or [Cygwin](http://www.cygwin.com/) installed and operational. Many of the commands used in this tutorial will _not_ work in a Windows command shell.

When it bears any significance, the current directory is going to be shown as part of the command, placed before the prompt character like so:
```console
[current-directory] $ …
```

**Note**: We would like to make it explicitly clear that we prefer typing out commands on the command line to pressing buttons in a graphical user interface. If you don't share that preference, you might _not_ be the right audience for Fluid Tools.

## Access to the Code

Starting from the first Fluid Tools version, the various versions of the Hello World! application presented herein can be found in the [Fluid Tools source tree](https://github.com/aqueance/fluid-tools/tree/master/tutorials) with slightly modified POM files to add license information, to make possible for the different versions to co-exist, and to suppress the `install` and `deploy` Maven goals.

# Hello World!

## Basic Java

Our starting point is the [Java Hello World](http://introcs.cs.princeton.edu/java/11hello/HelloWorld.java.html) application:

```java
public class HelloWorld {

    public static void main(String[] arguments) {
        System.out.println("Hello World!");
    }
}
```

Saving the above in a file named `HelloWorld.java` and running the Java compiler on the file, we now have our basic Java Hello World application:

```console
$ javac HelloWorld.java
$ java HelloWorld
Hello World!
$
```

## Maven Project

To make the basic Java version a Maven project, we need a simple Maven project descriptor:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Tutorial 1</name>
</project>
```

After creating a `hello-world` directory, saving the project descriptor above in a file named `hello-world/pom.xml`, and moving `HelloWorld.java` to `hello-world/src/main/java/`, we can now use Maven to compile and package the application, which can then be invoked from the resulting Java archive:

```console
[tutorial/hello-world-app] $ mvn -q package
[tutorial/hello-world-app] $ java -classpath target/hello-world-app-1.0-SNAPSHOT.jar HelloWorld
Hello World!
[tutorial/hello-world-app] $
```

## Executable JAR

Let's modify the Maven project descriptor to make the packaged Java archive executable. To that end, we must configure the Maven plugin responsible for packaging the compiled classes, to add the required entry to the archive's manifest.

The complete POM now looks like so:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Tutorial 1</name>

    <!-- Maven JAR plugin configured to add the manifest entry required by executable Java archives -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>

                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>HelloWorld</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

With these changes, Maven will now build a Java archive that, when executed, invokes our `HelloWorld` class:

```console
[tutorial/hello-world-app] $ mvn -q package
[tutorial/hello-world-app] $ java -jar target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world-app] $
```

## Fluid Tools Command Line Application

The Fluid Tools version of the Hello World application differs from the preceding one in one important detail:

> Rather than being the main class with a static method, the `HelloWorld` class is but one among possibly many dependency injected components in a dependency injection container.

In order to arrive at the first Fluid Tools version of the Hello World application, we need to slightly modify the `HelloWorld` class and the Maven project descriptor.

### `HelloWorld` Class

We make the following modifications to the `HelloWorld` class:

  * make it implement `Application`;
  * turn it into _the_ implementation of that interface;
  * move the contents of its `main` method to the body of the `run` method of the implemented interface;
  * apply some cosmetics to introduce more discipline in our coding style.

The cosmetic changes include moving the class into a package, making the class package protected and impossible to extend, and making method parameters impossible to re-assign. Even though these may not be all that relevant to a single class project, they introduce discipline that will come handy when the project evolves, which is something that projects often do.

The result now looks as follows:

```java
package tutorial;

import org.fluidity.composition.Component;
import org.fluidity.deployment.cli.Application;

@Component
final class HelloWorld implements Application {

    public void run(final String... arguments) {
        System.out.println("Hello World!");
    }
}
```

In the above, the `@Component` annotation tells Fluid Tools that the annotated class, `HelloWorld`, will be bound to its single interface, `Application`, in the dependency injection container populated for the application.

In effect, this small change turns the previously static code into a dependency injected component, even though at the moment it makes no use of that feature whatsoever.

To reflect the cosmetic changes, we must move the source file into a directory that matches its new package:

```console
[tutorial/hello-world-app] $ mkdir src/main/java/tutorial
[tutorial/hello-world-app] $ mv src/main/java/HelloWorld.java src/main/java/tutorial/
```

### Project Descriptor

The Maven project descriptor will be modified as well to create a JAR file that now contains some Fluid Tools classes and also some metadata automatically generated from the `@Component` annotated `HelloWorld` class.

The POM changes are as follows:

  * the Fluid Tools command line application related dependencies will be added;
  * the Fluid Tools composition plugin will be configured to process `@Component` annotated classes;
  * the Fluid Tools standalone JAR plugin will be configured to produce an executable JAR file;
  * the Maven JAR plugin configuration will be removed as it is no longer needed.

After these modifications, the POM now looks like this:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Tutorial 1</name>

    <!--
     Fluid Tools version declared as a property to avoid excessive repetition of this detail
     throughout this file
    -->
    <properties>
        <fluid.tools.version>1.0.0-SNAPSHOT</fluid.tools.version>
    </properties>

    <dependencies>

        <!-- Fluid Tools command line application related dependencies -->
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

        <!-- Fluid Tools logging implementation that suppresses all log messages -->
        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>logging-sink-impl</artifactId>
            <version>${fluid.tools.version}</version>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <!-- Fluid Tools Maven plugin to collect component binding information -->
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

            <!--
             Fluid Tools Maven plugin that packages all dependencies of this project
             into the Java archive
            -->
            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>
                <version>${fluid.tools.version}</version>

                <executions>
                    <execution>
                        <goals><goal>standalone</goal></goals>
                    </execution>
                </executions>

                <configuration>
                    <compact>true</compact>
                </configuration>

                <!--
                 Sets up a CLI launcher as the main class to find the packaged dependencies
                -->
                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>

        </plugins>
    </build>
</project>
```

Building and running the application should give no surprises:

```console
[tutorial/hello-world-app] $ mvn -q package
[tutorial/hello-world-app] $ java -jar target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world-app] $
```

Peeking into the Java archive executed above, however, should:

```console
[tutorial/hello-world-app] $ unzip -l target/hello-world-app-1.0-SNAPSHOT.jar | grep dependencies
        0  08-19-12 19:52   META-INF/dependencies/
    33787  08-19-12 19:52   META-INF/dependencies/foundation-impl-1.0.0-SNAPSHOT.jar
    13920  08-19-12 19:52   META-INF/dependencies/composition-container-spi-1.0.0-SNAPSHOT.jar
    22272  08-19-12 19:52   META-INF/dependencies/composition-api-1.0.0-SNAPSHOT.jar
    20714  08-19-12 19:52   META-INF/dependencies/composition-bootstrap-support-1.0.0-SNAPSHOT.jar
     4877  08-19-12 19:52   META-INF/dependencies/cli-bootstrap-1.0.0-SNAPSHOT.jar
    24739  08-19-12 19:52   META-INF/dependencies/composition-container-support-1.0.0-SNAPSHOT.jar
     9903  08-19-12 19:52   META-INF/dependencies/foundation-api-1.0.0-SNAPSHOT.jar
     6675  08-19-12 19:52   META-INF/dependencies/logging-sink-impl-1.0.0-SNAPSHOT.jar
     7420  08-19-12 19:52   META-INF/dependencies/composition-command-line-impl-1.0.0-SNAPSHOT.jar
    68347  08-19-12 19:52   META-INF/dependencies/composition-container-simple-impl-1.0.0-SNAPSHOT.jar
    86923  08-19-12 19:52   META-INF/dependencies/composition-container-support-impl-1.0.0-SNAPSHOT.jar
     3678  08-19-12 19:52   META-INF/dependencies/hello-world-app-1.0-SNAPSHOT.jar
     4308  08-19-12 19:52   META-INF/dependencies/cli-bootstrap-spi-1.0.0-SNAPSHOT.jar
[tutorial/hello-world-app] $
```

What you see above is a bunch of Java archives packaged inside the one we just invoked. These are, in fact, the dependencies of the Hello World! application and comprise its run-time class path, all packaged conveniently into a single executable archive.

We give you a moment for this to sink in: you have just created a fully self-containing archive with practically zero coding on your part to achieve that. If that doesn't make you curious then we don't know what will.

**For reference**, this version of the Hello World application can be found at https://github.com/aqueance/fluid-tools/tree/master/tutorials/tutorial-1

# Composition

In order to demonstrate the power of composition made possible by Fluid Tools, we are going to add dependencies to the Hello World application, both Java object dependencies and Maven project dependencies.

Our goals with this part of the tutorial are as follows:

  * unconstrained choices as to I/O in place of printing directly to the console;
  * fully re-usable components with dependencies that need not be [inverted][DIP];
  * full separation of concerns not only in the code but also in the build.

In this part of the tutorial, we will achieve these goals in small steps to show you what each step entails.

**Beware**, though: these changes are _utterly_ unnecessary in view of the extreme simplicity of the Hello World application. We introduce these changes _solely_ to demonstrate how, in more complex cases, Fluid Tools would help with these tasks.

## Single-Module Composition

As the first step, we are going to introduce a simple I/O component, `SimpleOutput`, for the `HelloWorld` class to use to output its message:

```java
package tutorial;

public interface SimpleOutput {

   void println(String message);
}
```

Now, since `SimpleOutput` is an interface, the Hello World application will not work without an implementation of that interface. Here's one that matches the current I/O strategy of printing directly to the console.

```java
package tutorial;

import org.fluidity.composition.Component;

@Component
final class SimpleOutputImpl implements SimpleOutput {

    public void println(final String message) {
        System.out.println(message);
    }
}
```

In order to make use of the simple I/O component by the `HelloWorld` class, we modify it like so:

```java
package tutorial;

import org.fluidity.composition.Component;
import org.fluidity.deployment.cli.Application;

@Component
final class HelloWorld implements Application {

    private final SimpleOutput output;

    HelloWorld(final SimpleOutput output) {
        this.output = output;
    }

    public void run(final String... arguments) {
        output.println("Hello World!");
    }
}
```

Saving the `SimpleOutput` interface in `src/main/java/tutorial/SimpleOutput.java` and the `SimpleOutputImpl` class in `src/main/java/tutorial/SimpleOutputimpl.java`, building and running the new application should give no surprises:

```console
[tutorial/hello-world-app] $ mvn -q package
[tutorial/hello-world-app] $ java -jar target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world-app] $
```

You may have noticed the _lack_ of explicit link to the `SimpleOutputImpl` class from the `HelloWorld` class and, for that matter, from the `SimpleOutput` interface that both classes depend on. The link is established by Fluid Tools based on the `@Component` annotation on the classes involved: `HelloWorld` and `SimpleOutputImpl`.

To those familiar with the [Dependency Inversion Principle][DIP]: these dependencies go from class to interface, or _from detail to abstraction_.

**For reference**, this version of the Hello World application can be found at https://github.com/aqueance/fluid-tools/tree/master/tutorials/tutorial-2

## Multi-Module Composition

Now that we have our basic setup, we are going to apply the [Single Responsibility Principle][SRP] to the Maven project structure of our Hello World application to achieve some separation of concerns.

To that end, we are going to introduce the following Maven project hierarchy:

  * `hello-world`: a new root project to encapsulate common build settings;
  * `hello-world/simple-output-api`: defines the `SimpleOutput` interface;
  * `hello-world/simple-output-default-impl`: implements the `SimpleOutput` interface to use the `System.out`;
  * `hello-world/hello-world-app`: contains the application class, `HelloWorld`.

Leaving the previous version of the Hello World application as it is, we execute the following commands to create the multi-module Maven project outlined above:

```console
[tutorial] $ mvn archetype:generate\
                 "-DprojectName=Hello World Root"\
                 -DgroupId=tutorial\
                 -DartifactId=hello-world\
                 -Dversion=1.0-SNAPSHOT\
                 -DarchetypeGroupId=org.fluidity.platform.archetypes\
                 -DarchetypeArtifactId=fluidity-root-module\
                 -DarchetypeVersion=1.0.0-SNAPSHOT\
                 -DinteractiveMode=false
[tutorial] $ cd hello-world
[tutorial/hello-world] $ mvn archetype:generate\
                             "-DprojectName=Simple Output API"\
                             -DgroupId=tutorial\
                             -DartifactId=simple-output-api\
                             -Dversion=1.0-SNAPSHOT\
                             -DarchetypeGroupId=org.fluidity.platform.archetypes\
                             -DarchetypeArtifactId=fluidity-api-module\
                             -DarchetypeVersion=1.0.0-SNAPSHOT\
                             -DinteractiveMode=false
[tutorial/hello-world] $ mvn archetype:generate\
                             "-DprojectName=Simple Output Default Implementation"\
                             -DgroupId=tutorial\
                             -DartifactId=simple-output-default-impl\
                             -Dversion=1.0-SNAPSHOT\
                             -DarchetypeGroupId=org.fluidity.platform.archetypes\
                             -DarchetypeArtifactId=fluidity-impl-module\
                             -DapiArtifactId=simple-output-api\
                             -DarchetypeVersion=1.0.0-SNAPSHOT\
                             -DinteractiveMode=false
[tutorial/hello-world] $ mvn archetype:generate\
                             "-DprojectName=Hello World Application"\
                             -DgroupId=tutorial\
                             -DartifactId=hello-world-app\
                             -Dversion=1.0-SNAPSHOT\
                             -DarchetypeGroupId=org.fluidity.platform.archetypes\
                             -DarchetypeArtifactId=fluidity-standalone-jar\
                             -DarchetypeVersion=1.0.0-SNAPSHOT\
                             -DinteractiveMode=false
```

After creating the basic module structure with some sample code, the next step is to remove the sample code and replace it with code from the previous incarnation of the Hello World application.

But before issuing the following commands, make sure you are in the newly created `hello-world` directory:

```console
[tutorial/hello-world] $ find . -name \*.java -delete
[tutorial/hello-world] $ cp ../hello-world-app/src/main/java/tutorial/HelloWorld.java\
                            hello-world-app/src/main/java/tutorial/
[tutorial/hello-world] $ cp ../hello-world-app/src/main/java/tutorial/SimpleOutput.java\
                            simple-output-api/src/main/java/tutorial/
[tutorial/hello-world] $ cp ../hello-world-app/src/main/java/tutorial/SimpleOutputImpl.java\
                            simple-output-default-impl/src/main/java/tutorial/
```

For reference, after the last command above, you should have the following files in the following places:
```console
hello-world/pom.xml
hello-world/hello-world-app/pom.xml
hello-world/simple-output-api/pom.xml
hello-world/simple-output-default-impl/pom.xml
hello-world/hello-world-app/src/main/java/tutorial/HelloWorld.java
hello-world/simple-output-api/src/main/java/tutorial/SimpleOutput.java
hello-world/simple-output-default-impl/src/main/java/tutorial/SimpleOutputImpl.java
```

Next, we need to add to the `hello-world-app` module a dependency to the `simple-output-default-impl` module for the Hello World application to find the `SimpleOutputImpl` component at run time. That will also pull in `simple-output-api` that contains the `SimpleOutput` interface needed by the `HelloWorld` class.

Finally, we uncomment the logging related dependencies from `hello-world/pom.xml` as instructed therein, without which the standard out stream would be used for logging at debug level and that would result in too much noise on the console when the application is invoked.

With these changes, the project descriptors look so:

### `hello-world/pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>tutorial</groupId>
    <artifactId>hello-world</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>Hello World Tutorial 3</name>

    <prerequisites>
        <maven>3.1.0</maven>
    </prerequisites>

    <properties>
        <fluid.tools.version>1.0.0-SNAPSHOT</fluid.tools.version>
        <osgi.specification.version>4.3.0</osgi.specification.version>
        <osgi.import.core>org.osgi.framework;version=1.4</osgi.import.core>
    </properties>

    <build>
        <defaultGoal>package</defaultGoal>

        <pluginManagement>
            <plugins>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>2.3.2</version>

                    <configuration>
                        <source>1.8</source>
                        <target>1.8</target>
                        <encoding>UTF-8</encoding>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-resources-plugin</artifactId>
                    <version>2.6</version>

                    <configuration>
                        <encoding>UTF-8</encoding>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>2.12.4</version>

                    <configuration>
                        <useFile>false</useFile>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-jar-plugin</artifactId>
                    <version>2.3.2</version>
                </plugin>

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

                    <configuration>
                        <compact>true</compact>
                    </configuration>
                </plugin>

            </plugins>
        </pluginManagement>
    </build>

    <modules>
        <module>simple-output-api</module>
        <module>simple-output-default-impl</module>
        <module>hello-world-app</module>
    </modules>
</project>
```

### `hello-world/simple-output-api/pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>simple-output-api</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Simple Output API</name>

    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-component-api</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

    </dependencies>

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

        </plugins>
    </build>
</project>
```

### `hello-world/simple-output-default-impl/pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>simple-output-default-impl</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Simple Output Default Implementation</name>

    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>simple-output-api</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-tests</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

        </plugins>
    </build>
</project>
```

### `hello-world/hello-world-app/pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Application</name>

    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>simple-output-default-impl</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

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

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>

        </plugins>
    </build>
</project>
```

The build process and its result remain as they were, except that the executable Java archive is now under a new subdirectory:

```console
[tutorial/hello-world] $ mvn -q package
[tutorial/hello-world] $ java -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world] $
```

**For reference**, this version of the Hello World application can be found at https://github.com/aqueance/fluid-tools/tree/master/tutorials/tutorial-3

## Component Binding

As we pointed out earlier, there was no explicit link from the `HelloWorld` class to the `SimpleOutputImpl` class. The two are connected because the `simple-output-default-impl` Java archive that contains the latter class is present among the dependencies of the `hello-world-app` Java archive:

```console
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | grep simple-output
     2076  08-20-12 20:55   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
     3421  08-20-12 20:55   META-INF/dependencies/simple-output-default-impl-1.0-SNAPSHOT.jar
[tutorial/hello-world] $
```

That is a very loose connection that begs to be exploited: we are going to create another implementation of the `SimpleOutput` interface and see what happens if we include _that_ among the dependencies of the `hello-world-app` module, in place of the one it currently contains.

Having multiple implementations of the same component interface is useful when you need to make builds for different contexts and handling such a scenario is what this step in the tutorial is meant to demonstrate.

In order to isolate the new implementation of the `SimpleOutput` interface from the existing one, we will create a new Maven module:

```console
[tutorial/hello-world] $ mvn archetype:generate\
                             "-DprojectName=Simple Output Logging Implementation"\
                             -DgroupId=tutorial\
                             -DartifactId=simple-output-logging-impl\
                             -Dversion=1.0-SNAPSHOT\
                             -DarchetypeGroupId=org.fluidity.platform.archetypes\
                             -DarchetypeArtifactId=fluidity-impl-module\
                             -DapiArtifactId=simple-output-api\
                             -DarchetypeVersion=1.0.0-SNAPSHOT\
                             -DinteractiveMode=false
```

Since the above command generates sample code as well, don't forget to delete that before proceeding:

```console
[tutorial/hello-world] $ find simple-output-logging-impl -name \*.java -delete
```

The `modules` section of the root project descriptor, `hello-world/pom.xml`, now looks like this:

```xml
    <modules>
        <module>simple-output-api</module>
        <module>simple-output-default-impl</module>
        <module>simple-output-logging-impl</module>
        <module>hello-world-app</module>
    </modules>
```

The project descriptor of the new module, `hello-world/simple-output-logging-impl/pom.xml`, looks like this:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>simple-output-logging-impl</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Simple Output Logging Implementation</name>

    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>simple-output-api</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-tests</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

        </plugins>
    </build>
</project>
```

To implement the logging version of the `SimpleOutput` implementation, save the following as `hello-world/simple-output-logging-impl/src/main/java/tutorial/SimpleLoggingImpl.java`:

```java
package tutorial;

import org.fluidity.composition.Component;
import org.fluidity.foundation.Log;

@Component
final class SimpleLoggingImpl implements SimpleOutput {

    private final Log<?> log;

    SimpleLoggingImpl(final Log<SimpleLoggingImpl> log) {
        this.log = log;
    }

    public void println(final String message) {
        log.info(message);
    }
}
```

The above implementation uses a logging component from Fluid Tools, `Log`, to output the messages to. Now, if you inspect the dependencies declared in `hello-world/hello-world-app/pom.xml`, you will find the followings:

```xml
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
```

The above configures the Hello World application to use Apache `commons-logging` for logging, and configures Fluid Tools to adapt its `Log` interface thereto.

### Choosing the Implementation

We now have two implementations of the `SimpleOutput` interface. In order to be able to conveniently choose between those two implementations, we are going to introduce two Maven build profiles for the `hello-world-app` module:

  1. one that declares a dependency on the `simple-output-logging-impl` module, and
  1. another that declares a dependency on the `simple-output-default-impl` module.

To switch between the two profiles, we are going to activate one or the other based on the presence or absence of a system property, `logging`, respectively.

The `hello-world/hello-world-app/pom.xml` project descriptor now looks like this:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Application</name>

    <dependencies>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
            <version>${fluid.tools.version}</version>
            <type>pom</type>
        </dependency>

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

    </dependencies>

    <profiles>
        <profile>
            <id>logging</id>
            <activation><property><name>logging</name></property></activation>

            <dependencies>
                <dependency>
                    <groupId>${project.groupId}</groupId>
                    <artifactId>simple-output-logging-impl</artifactId>
                    <version>${project.version}</version>
                </dependency>
            </dependencies>
        </profile>

        <profile>
            <id>stdout</id>
            <activation><property><name>!logging</name></property></activation>

            <dependencies>
                <dependency>
                    <groupId>${project.groupId}</groupId>
                    <artifactId>simple-output-default-impl</artifactId>
                    <version>${project.version}</version>
                </dependency>
            </dependencies>
        </profile>
    </profiles>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>

        </plugins>
    </build>
</project>
```

Observe that the two profiles do nothing more than add a dependency on the Maven module containing the respective implementation of the `SimpleOutput` interface.

Building the project _without_ the new system property, `logging`, yields the following results:

```console
[tutorial/hello-world] $ mvn -q clean package
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | grep simple-output
     2076  08-20-12 20:55   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
     3421  08-20-12 20:55   META-INF/dependencies/simple-output-default-impl-1.0-SNAPSHOT.jar
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world] $
```

Building the project _with_ the new system property yields the following results:

```console
[tutorial/hello-world] $ mvn -q clean package -Dlogging
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | grep simple-output
     2075  08-20-12 20:58   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
     3528  08-20-12 20:58   META-INF/dependencies/simple-output-logging-impl-1.0-SNAPSHOT.jar
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
[INFO] SimpleLoggingImpl - Hello World!
[tutorial/hello-world] $
```

Note the different format for the "Hello World!" output and the difference in the list of Java archives packaged in the application package.

**For reference**, this version of the Hello World application can be found at https://github.com/aqueance/fluid-tools/tree/master/tutorials/tutorial-4

## Full Separation of Concerns

We need one more application of the [Single Responsibility Principle][SRP] to be able to demonstrate composition in action, as our `hello-world-app` Maven project still has two responsibilities:

  1. define the `Hello World` class, and
  1. specify what artifacts will make up the Hello World application.

To separate these concerns, we are going to introduce yet another new Maven module and, after deleting the generated sample code, move the `Hello World` class in there:

```console
[tutorial/hello-world] $ mvn archetype:generate\
                             "-DprojectName=Hello World Implementation"\
                             -DgroupId=tutorial\
                             -DartifactId=hello-world-impl\
                             -Dversion=1.0-SNAPSHOT\
                             -DarchetypeGroupId=org.fluidity.platform.archetypes\
                             -DarchetypeArtifactId=fluidity-impl-module\
                             -DapiArtifactId=simple-output-api\
                             -DarchetypeVersion=1.0.0-SNAPSHOT\
                             -DinteractiveMode=false
[tutorial/hello-world] $ find hello-world-impl -name \*.java -delete
[tutorial/hello-world] $ mv hello-world-app/src/main/java/tutorial/HelloWorld.java\
                            hello-world-impl/src/main/java/tutorial/
```

The new module's project descriptor, `hello-world-impl/pom.xml` will look like this:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-impl</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Implementation</name>

    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>simple-output-api</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.fluidity.platform</groupId>
            <artifactId>fluid-tools-cli-application</artifactId>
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

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>composition-maven-plugin</artifactId>
            </plugin>

        </plugins>
    </build>
</project>
```

We will also modify the application's project descriptor, `hello-world-app/pom.xml`, by making it depend on the new module, `hello-world-impl`, and by adding two more profiles to choose between two logging implementations:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>tutorial</groupId>
        <artifactId>hello-world</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <groupId>tutorial</groupId>
    <artifactId>hello-world-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Hello World Application</name>

    <dependencies>

        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>hello-world-impl</artifactId>
            <version>${project.version}</version>
        </dependency>

    </dependencies>

    <profiles>
        <profile>
            <id>logging</id>
            <activation><property><name>logging</name></property></activation>

            <dependencies>
                <dependency>
                    <groupId>${project.groupId}</groupId>
                    <artifactId>simple-output-logging-impl</artifactId>
                    <version>${project.version}</version>
                </dependency>
            </dependencies>
        </profile>

        <profile>
            <id>stdout</id>
            <activation><property><name>!logging</name></property></activation>

            <dependencies>
                <dependency>
                    <groupId>${project.groupId}</groupId>
                    <artifactId>simple-output-default-impl</artifactId>
                    <version>${project.version}</version>
                </dependency>
            </dependencies>
        </profile>

        <profile>
            <id>verbose</id>
            <activation><property><name>verbose</name></property></activation>

            <dependencies>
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
            </dependencies>
        </profile>

        <profile>
            <id>suppressed</id>
            <activation><property><name>!verbose</name></property></activation>

            <dependencies>
                <dependency>
                    <groupId>org.fluidity.platform</groupId>
                    <artifactId>logging-sink-impl</artifactId>
                    <version>${fluid.tools.version}</version>
                </dependency>
            </dependencies>
        </profile>
    </profiles>

    <build>
        <plugins>

            <plugin>
                <groupId>org.fluidity.platform</groupId>
                <artifactId>standalone-jar-maven-plugin</artifactId>
                <version>${fluid.tools.version}</version>

                <dependencies>
                    <dependency>
                        <groupId>org.fluidity.platform</groupId>
                        <artifactId>jar-manifest-command-launcher-impl</artifactId>
                        <version>${fluid.tools.version}</version>
                    </dependency>
                </dependencies>
            </plugin>

        </plugins>
    </build>
</project>
```

The final root project descriptor, with the new module added, now looks so:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>tutorial</groupId>
    <artifactId>hello-world</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>Hello World Root</name>

    <prerequisites>
        <maven>3.1.0</maven>
    </prerequisites>

    <properties>
        <fluid.tools.version>1.0.0-SNAPSHOT</fluid.tools.version>
        <osgi.specification.version>4.3.0</osgi.specification.version>
        <osgi.import.core>org.osgi.framework;version=1.4</osgi.import.core>
    </properties>

    <build>
        <defaultGoal>package</defaultGoal>

        <pluginManagement>
            <plugins>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>2.3.2</version>

                    <configuration>
                        <source>1.8</source>
                        <target>1.8</target>
                        <encoding>UTF-8</encoding>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-resources-plugin</artifactId>
                    <version>2.6</version>

                    <configuration>
                        <encoding>UTF-8</encoding>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>2.12.4</version>

                    <configuration>
                        <useFile>false</useFile>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-jar-plugin</artifactId>
                    <version>2.3.2</version>
                </plugin>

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
    </build>

    <modules>
        <module>simple-output-api</module>
        <module>simple-output-default-impl</module>
        <module>simple-output-logging-impl</module>
        <module>hello-world-impl</module>
        <module>hello-world-app</module>
    </modules>
</project>
```

Building the project _without_ any system property yields the following results:

```console
[tutorial/hello-world] $ mvn -q clean package
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | egrep 'simple-output|logging'
     2076  08-23-12 23:35   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
     3421  08-23-12 23:35   META-INF/dependencies/simple-output-default-impl-1.0-SNAPSHOT.jar
     6505  08-23-12 23:35   META-INF/dependencies/logging-sink-impl-1.0.0-SNAPSHOT.jar
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
Hello World!
[tutorial/hello-world] $
```

Building the project _with_ both new system properties, `logging` and `verbose`, yields the following results:

```console
[tutorial/hello-world] $ mvn -q clean package -Dlogging -Dverbose
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | egrep 'simple-output|logging'
     2077  08-23-12 23:36   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
    60686  08-23-12 23:36   META-INF/dependencies/commons-logging-1.1.1.jar
     3528  08-23-12 23:36   META-INF/dependencies/simple-output-logging-impl-1.0-SNAPSHOT.jar
     8071  08-23-12 23:36   META-INF/dependencies/logging-commons-impl-1.0.0-SNAPSHOT.jar
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
[INFO] SimpleLoggingImpl - Hello World!
[tutorial/hello-world] $
```

Building the project with only _one_ of the system properties, `logging`, yields the following results:

```console
[tutorial/hello-world] $ mvn -q clean package -Dlogging
[tutorial/hello-world] $ unzip -l hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar | egrep 'simple-output|logging'
     2077  08-23-12 23:37   META-INF/dependencies/simple-output-api-1.0-SNAPSHOT.jar
     3530  08-23-12 23:37   META-INF/dependencies/simple-output-logging-impl-1.0-SNAPSHOT.jar
     6505  08-23-12 23:37   META-INF/dependencies/logging-sink-impl-1.0.0-SNAPSHOT.jar
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
[tutorial/hello-world] $
```

Note the lack of any output from the application, which is expected since log messages end up in the "sink".

**For reference**, this version of the Hello World application can be found at https://github.com/aqueance/fluid-tools/tree/master/tutorials/tutorial-5

# Closing Remarks

Although rather convoluted for a simple Hello World application, the final version exhibits a notable trait: the various fully functional versions of the executable are produced by mixing and matching the available implementations of the various abstractions used within, namely `SimpleOutput` and `Log`, without having to touch any source code.

In fact, you may have noted that in the last few versions we only modified build configurations, and through that we've been merely manipulating the run-time class path of our application.

Such predisposition to composition comes from a liberal application of the [Dependency Inversion Principle][DIP], which Fluid Tools makes effortless to do.

As a side note, you can see what goes on behind the curtains by enabling debug logging with the verbose logging version:

```console
[tutorial/hello-world] $ mvn -q clean package -Dlogging -Dverbose
[tutorial/hello-world] $ java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog\
                              -Dorg.apache.commons.logging.simplelog.defaultlog=debug\
                              -jar hello-world-app/target/hello-world-app-1.0-SNAPSHOT.jar
[REDACTED to protect the innocent]
[tutorial/hello-world] $
```

The startup log produced at debug level is discussed in the [[Troubleshooting|User Guide - TroubleShooting]] section of the [[User Guide|User Guide - Introduction]].

There's one key details that we'd like to mention in passing: what you see happening there works without regard to where classes are loaded from, be it Java archives in the local file system, a directory with class files, a network server, a database, or Java archives embedded in a Java archive embedded in another Java archive, etc.

Imparting the ability to load classes from nested packaging at any depth is another distinguishing feature of Fluid Tools. It opens up new avenues in packaging and deployment, and brings the component discovery capabilities of Fluid Tools beyond what has been achievable before.

  [DIP]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgMjdlMWIzNGUtZTQ0NC00ZjQ5LTkwYzQtZjRhMDRlNTQ3ZGMz/view>
  [SRP]: <https://drive.google.com/file/d/0ByOwmqah_nuGNHEtcU5OekdDMkk/view>
