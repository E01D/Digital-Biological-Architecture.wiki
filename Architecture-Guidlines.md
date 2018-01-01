# Introduction

The purpose of this page is how to put all the design patterns together to actually build a solution that does not collapse under its own weight.  

Some of the questions that are approached by this article include:
* How can a large reusable client-server system be designed?
* How do you instigate and boot a system?
* What pieces are needed and at what level?
* Should as an architect I be concerned with speed or functionality first?

# Getting off the Ground

## Speed or Functionality
As a developer, you should be focused on functionality first while keeping speed in mind.  If the code is fast, but does not work and accomplish anything, than it is worthless.  The opposite is not true.  Thus when designing a system and you are typing code that is inefficient, try not to worry about it on the first pass.  

## Managers
A note to managers.  It is possible you are going to want everything yesterday and you are going to expect that as developers that they can write the entire system in one pass.  Please do not take either of these mindsets.  They are wrong.  The first will burn out your team.  The second means you are afraid of change and are pressuring your developers to code everything perfectly the first pass.  Do you write English papers without drafts?  No.  So please do not expect your developers to not do the same.


# Library Naming

CompanyName.ConceptHierarchy.(n levels).Partition

Here are some names of assemblies used by Evobolics:

* E01D
* E01D.Framework
* E01D.Base.Security.Api
* E01D.Base.Security.Models

## Project Levels
* .Framework
* (no suffix)
* .All

**.Framework Projects**
These are low level projects that should have a minimal number of dependencies, if any.  They are used often to provide interfaces that other projects may reference.  They often are used to enable the projects without suffixes to reference other projects without creating circular dependencies.  The use of this suffix should not result in folder being created unless no other general folder has been previous created.  

**(no suffix)**
These are the standard projects.  If they are part of a larger project scope, e.g. [Typal Architecture Pattern](https://github.com/E01D/Architecture/wiki/Pattern%3A-Framework%3A-Typal), then they should not reference any sub projects.  They can reference projects with the .Framework extension.

**.All Projects**
These projects are top level projects that can and often do reference sub projects and Framework projects.  They are meant to provide an consistent API to the entire project scope.  The use of this suffix should not result in folder being created.


# Library Structure

## Have a framework library

The first thing a solution needs is to have a library that can contain the basic of the basic code.  

This library should be very skimpy on filling out any APIs.  Any APIs here should be defined by using interfaces and then fully built out in libraries that reference this base level framework.

The Evobolics base library is the E01D.Framework. It contains the following features.
* Associations
* Context Objects
* Dynamic Collections Exposure
* Exceptions
* The X Class
* Logging

### Associations

### Context Objects

Any major framework should have the idea of a client server architecture and need to handling layering of calls.   The use of contexts go a long way of setting up a solution for success when used correctly.  The two most important things that a context can provide are:
* Security Information
  * User Information
  * Token (e.g. JWT token)
* Transaction information

For more information on why context objects are incorporated into the application, please see the article discussing the Context Object Pattern. 

### The X Class

## Have a library that puts it all together

The Evooblics "top level" base library is named E01D.

## Keep functionalty and models separate


# Testing
Include the tests with the assembly.  A lot of firms do not do this, but really I do not see the point of why not.  Given that all the tests are in their own namespace, the only real dependency is the NUnit.Framework which is an MIT licensed library and has not serious affect of being part of the solution.