# Introduction

These are helpful guidelines for a team to follow when working with C# projects and solutions.

# Guidelines

## Naming Conventions

### Namespaces

Namespace structure is something that is extremely team and solution driven.  Traditionally, namespaces start with the names of the company, followed by the name of the product, and then are structured based on how the the development team structures the code.  Here at Evobolics, we use a slightly different pattern.  We start all of our namespaces with "Root", and then tack one of four sub namespaces for what type of files are being developed.  The next level specify what type of code is contained in the sub folders.  The company name is appended next.  Finally, the remainder of the namespace follows how the code is structured.  This structure is used to reduce the amount of refactoring that needed and helps keep the methods (APIs) separate from the models to enable evolvable code.  In addition, it enables code from multiple different organizations exist under one umbrella since the company name is not the root name.  Last, the test cases can reside in the same assembly, being split off from the rest of the code through the Testing.Tests namespace.  This allows for the test cases to be exist within the same assembly and for the test cases to be mirrored from the Coding.Code namespace.

Here is an example of a namespace used in Evobolics projects:
```csharp
Root.Coding.Code.Models.Contextual
```

Here is the above namespace broken down into the five parts:
* Level 0 - Root
* Level 1 - Coding.Code
* Level 2 - Models
* Level 3 - Company Name
* Level 4 - Contextual

The following is the general specification used.

Level 0: Root (not company name)

Level 1: Coding.Code, Coding.Resources, Testing.Tests, or Testing.Code

Level 2: Models, Api, Exts, Domains, Enums, Attributes

Level 3: E01D / Company Name

Level 4: Finally what is it.


### Variable Names

```csharp
xyz
```

### Field Names

#### Private

```csharp
_APrivateField
```

#### Public

```csharp
APublicField
```

### Parameter Names

```csharp
args
```

### Class Names

```csharp
ThisIsMyClass
```

### Interfaces Names

There are two choices here. 

The standard is start the interface name with an I and then spell out the rest of the name.  For example IContext.  This is prefered by most .NET developers as it is the standard Microsoft way of doing things.  The negative here is that all the interfaces in a namespace are not alphabetically next to their class names and it makes it hard to determine when building out an architecture if the interface is present or not for a concept without scrolling.  

```csharp
IInterfaceName
```

The second way is to spell out the name of the interface end the interface name with an _I suffix.  For example Context_I.  This method keeps the interface name next to the class name in the solution explorer and the file system without any addins to visual studio.  


```csharp
InterfaceName_I
```

## Type Guidelines

### A Type Should Have a Single Purpose

### A Single Type Declaration Should Exists Per File (In General)

The only exception to this rule should be when declaring a non-generic and a generic version of the same type in the same file.  For instance, lets say you have a result class.  The result could be just a boolean value of whether or not the operation is successful, or it could return a data value.  The version of the type that returns the data value could be generic, and the one that does not 

## Member Guidelines

# References

[C# Coding Conventions (C# Programming Guide) | Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)