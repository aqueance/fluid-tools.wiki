# Introduction

Fluid Tools is a collection of Java libraries that makes it possible for you to work with significantly simpler code than you otherwise could. These libraries form a thin platform layer that addresses a [[fundamental issue|User Guide - Introduction#the-basic-problem]] in a novel way, thereby eliminating from higher level application code _almost all_ logic that would otherwise have to deal with that fundamental issue.

Efficient use of Fluid Tools _requires_ a good understanding of the foundations of constructing and executing Java applications, from the intricacies and limitations of the Java runtime, to those of [Maven](http://maven.apache.org). With that background, we trust you will find Fluid Tools of tremendous use; without that background, you might not be able to fully appreciate what Fluid Tools has to offer.

## The Basic Problem
A well designed system implemented with an object-oriented approach consists of connected objects. _Getting_ these objects connected is a problem _every_ such system must solve. As the complexity of a system grows, the complexity of connections between its components and the costs of managing those connections grow even more.

This is so basic and so prevalent an issue that, remaining practically unresolved for decades, may have been the single biggest barrier that prevented key object-oriented principles from being fully applied, and conditioned generations of developers to blunt their creativity to the point of near blindness to the very existence of this fundamental issue.

In our view, just as the advent of coding editors that _understood_ the programming language finally enabled and brought to mainstream use carefree refactoring, the eventual elimination of the fundamental issue of getting objects connected will finally lift an invisible barrier to creativity and give object-oriented principles the practical applicability they so sorely need before their value can be fully appreciated.

However, we do not wish to impose our views on anyone. We have developed Fluid Tools with joy, and made this document with the intention of sharing that joy with you. If our position, explicit in this document and permeating Fluid Tools itself, is not something you could agree with then you have little use of Fluid Tools and you are not likely learn anything useful from this document.

We have listed some object-oriented principles that we found enlightening. You may have heard of them and if so, chances are you found them more or less impractical – and they probably were. That is exactly why we think Fluid Tools is important.

The list may look scary at first but the few key ideas they try to convey are essentially simple:
  * Overview of the [Principles and Patterns][OOD] that follow:
  * [Open-Closed Principle][OCP]
  * [Liskov Substitution Principle][LSP]
  * [Dependency Inversion Principle][DIP]
  * [Interface Segregation Principle][ISP]
  * [Single Responsibility Principle][SRP]
  * [Granularity][Granularity] (Release-Reuse Equivalence Principle, Common Reuse Principle, Common Closure Principle, Acyclic Dependencies Principle)
  * [Stability][Stability] (Stable Dependencies Principle, Stable Abstractions Principle)
  * [Inheritance vs. Delegation][Delegation]
  * [Design Quality Metrics][Quality]

  [OOD]: <http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod>
  [OCP]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgN2M5MTkwM2EtNWFkZC00ZTI3LWFjZTUtNTFhZGZiYmUzODc1/view>
  [LSP]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgNzAzZjA5ZmItNjU3NS00MzQ5LTkwYjMtMDJhNDU5ZTM0MTlh/view>
  [DIP]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgMjdlMWIzNGUtZTQ0NC00ZjQ5LTkwYzQtZjRhMDRlNTQ3ZGMz/view>
  [ISP]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgOTViYjJhYzMtMzYxMC00MzFjLWJjMzYtOGJiMDc5N2JkYmJi/view>
  [SRP]: <https://drive.google.com/file/d/0ByOwmqah_nuGNHEtcU5OekdDMkk/view>
  [Granularity]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgOGM2ZGFhNmYtNmE4ZS00OGY5LWFkZTYtMjE0ZGNjODQ0MjEx/view>
  [Stability]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgZjI3OTU4ZTAtYmM4Mi00MWMyLTgxN2YtMzk5YTY1NTViNTBh/view>
  [Quality]: <https://drive.google.com/a/cleancoder.com/file/d/0BwhCYaYDn8EgMGE4NzNmYmUtZmY1NC00YTc2LTljMjAtNDI4Y2ExMTJkZDFm/view>
  [Delegation]: <https://drive.google.com/file/d/0BwhCYaYDn8EgOTBlMzMyZDMtYTIzNi00MzBkLWEyZTYtZjlmNzAwNTBmMzQ3/view>

Many of these principles relate to subtle phenomena with long term effects, but there are a few lessons there with direct and immediate effect as well.

When dealing with dependencies, the most important lesson concerns the _[mechanics][Stability]_ of dependence:
> Dependence is a two-way conduit of _force_. If **A** depends on **B**, then that dependency allows the relative _stability_ of **A** to exert force _against_ changing **B**, and the relative _instability_ of **B** to exert force _to_ change **A**.
>
> In other words, if **B** is _less_ stable than **A** then **A**'s dependence on **B** weakens _both_ the flexibility _and_ the stability of the composite.

The second most important lesson is that dependencies can be _[inverted][DIP]_.

If you are still here, we assume that you are at least willing to give object-oriented principles a chance. If you don't already know them to be useful from experience, we advise you to apply your understanding and analytical abilities to the discussions of these object-oriented principles, and see how they apply to your daily software development work.

### Fluidity
The concept of _fluidity_, and hence the name _Fluid_ Tools, originates from a study of these documents, the first one of which, [Principles and Patterns](http://www.objectmentor.com/resources/articles/Principles_and_Patterns.pdf), describes the four primary _Symptoms of Rotting Design_, which are: _rigidity_, _fragility_, _immobility_, and _viscosity_.

Fluidity is conceived to represent the _opposite_ of these characteristics and so describes the liquid-like nature of code based on Fluid Tools.

## Connecting Objects
The authors have seen an evolution of the solutions to the problem of getting objects connected together, from the naive cases of hard-wired class to class dependence, through XML configured interface to class mappings, to programmatically populated dependency injection containers, and observed a resurgence in productivity at every step along the way.

From these well known approaches to dependency injection we pushed further; from breaking up the global component registration logic code to small pieces and moving these pieces to where the components came from, through automatic discovery of these pieces of code, to automatic generation thereof, we finally reached a level of simplicity that seems difficult to improve any further:

> A complete elimination, or in rare cases the isolation, of explicitly coded logic that deals with object dependencies.

By the elimination of _plumbing_ logic from your code, Fluid Tools offers practical means to achieve _software composition_ – that is, formation of software applications by putting together, or _composing_, small reusable components.

In contrast to some other approaches to software composition, Fluid Tools aims at _applying_ object oriented principles rather than "augmenting" or "improving" them, and employs _no_ code generation or other tricks to change your software code at run time. You don't need to learn new ways of coding or thinking to use Fluid Tools, although you would greatly benefit from understanding and applying the [principles of object oriented design](http://www.objectmentor.com/resources/articles/Principles_and_Patterns.pdf).

## Benefits & Costs
The power of Fluid Tools lies in its almost complete invisibility to the developer, which is achieved by the synergy of several factors:
  * overloading an unavoidable basic mechanism in the Java language to declare component dependencies,
  * automatic generation of component interface to implementation mappings _at build time_,
  * automatic discovery of available mappings at run time and population of a hierarchy of dependency injection containers therewith, and
  * natural mapping of the dependency injection container hierarchy to the class loader hierarchy.

In practice, this makes it possible to design your code without regard to how the application using it will be structured, what component a dependency will resolve to, or how components will be found and instantiated. You can fully focus on the action instead; that is, what the components actually _do_.

In most cases, the exposure you get to Fluid Tools is a single Java annotation, with a couple of interfaces and classes at the boundaries of your application, and a few Maven plugins to use in your Maven project descriptors.

## System Requirements
Fluid Tools requires **Java 6+** at run time with **Maven 3.1.0+**.

The combined size of all Fluid Tools libraries is

  * **464 KB** for command line applications,
  * **456 KB** for servlet based web applications,
  * **515 KB** for standalone OSGi applications with **24 KB** in each embedded bundle,
  * **517 KB** for standalone OSGi bundles, and
  * **42 KB** of additional features.

With only **15 lines** of compiled code per production class on average, these numbers are highly inflated due to class file overhead.

## Conventions
Throughout this document, we use `monospace` font to present Java code, file content, shell commands, or parts thereof.

When we present Java code, we will omit all access modifiers for brevity, unless they serve to make a point.

When we mention Fluid Tools classes and omit detailed description thereof, we ask you to refer to the Javadoc of said classes for details and reference.

### Definitions
The comprehensibility of this document depends on a few terms with specific meaning. These are:

##### Class
> Depending on the context, the term _class_ denotes a Java class – as opposed to a Java interface –, or a `Class` object in Java.

##### Object
> The term _object_ refers to an instance of a _class_. The term _class object_ is used to refer to the run-time _object_ that represents a _class_.

##### Component
> The term _component_ refers to an _object_ with instance fields referring to other _components_ where the values of these references are received as constructor arguments or, in rare cases, assigned post-instantiation.

##### Interface
> The term _interface_ denotes a set of method definitions exported by one or more _objects_ for use by other _objects_. The methods of an _interface_ are normally defined by one or more Java interfaces or abstract _classes_ and sometimes concrete _classes_.

##### Component Interface
> The term _component interface_ refers to the set of methods a _component_ exposes to access the functionality of the _component_.

##### Module
> A _module_ is a collection of files packaged together and used as part of a larger whole, typically an application or another module. Typically, a module is a collection of compiled Java _classes_ and related resources packaged in a JAR file to be imported by some application.

##### Module Interface
> The term _module interface_ refers to the Java _interfaces_, exceptions and maybe abstract _classes_ contained in a _module_, including especially the _component interfaces_ in that _module_.

##### Container
> Unless otherwise qualified, the term _container_ refers to a _dependency injection container_, discussed in the [[Dependency Injection Containers|User Guide - Overview#overview_dependency-injection_dependency-injection-containers]] section.

##### Component Group
> A _component group_ is a collection of components that implement a common interface or extend a common super class that has been designated as the _component group interface_. Individual members of a component group cannot be referenced as a dependency unless that particular class is also a _component_. Members other than _components_ are instantiated for every resolved dependency injected reference to the _component group_.

##### Component Group Interface
> The common interface or super class of a collection of components.

[[Next Section|User Guide - Overview]]