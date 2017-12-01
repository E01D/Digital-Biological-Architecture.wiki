# Introduction

The purpose of this page is how to put all the design patterns together to actually build a solution that does not collapse under its own weight.  

# Library Naming

# Library Structure
##Have a framework library
The first thing a solution needs is to have a library that can contain the basic of the basic code.  

The Evobolics base library is the E01D.Framework. It contains the following features.
* Context
* Exceptions
* The X Class

### Context Objects

For more information on why context objects are incorporated into the application, please see the article discussing the Context Object Pattern

### The X Class

##Have a library that puts it all together

The Evooblics "top level" base library is named E01D.

## Keep functionalty and models separate


# Testing
Include the tests with the assembly.  A lot of firms do not do this, but really I do not see the point of why not.  Given that all the tests are in their own namespace, the only real dependency is the NUnit.Framework which is an MIT licensed library and has not serious affect of being part of the solution.