# Introduction

These are helpful guidelines for a team to follow when working with C# projects and solutions.

# Guidelines

## Naming Conventions



### Namespaces

Disclaimer: This is something that is very much team driven.  

Level 0
Root (not company name)

Level 1:
Coding.Code
Coding.Resources
Testing.Tests
Testing.Code

Level 2:
Models
Api
Exts
Domains
Enums
Attributes

Level 3:
E01D / Company Name

Level 4:
Finally what is it.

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

# References

[C# Coding Conventions (C# Programming Guide) | Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)