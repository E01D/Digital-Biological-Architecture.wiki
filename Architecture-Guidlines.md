# Introduction

The purpose of this page is how to put all the design patterns together to actually build a solution that does not collapse under its own weight.  

Some of the questions that are approached by this article include:
* How can a large reusable client-server system be designed?
* How do you instigate and boot a system?
* What pieces are needed and at what level?
* Should as an architect I be concerned with speed or functionality first?


# Library Naming

CompanyName.ConceptHierarchy.(n levels).Partition

Here are some names of assemblies used by Evobolics:

* E01D
* E01D.Framework
* E01D.Base.Security.Api
* E01D.Base.Security.Models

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