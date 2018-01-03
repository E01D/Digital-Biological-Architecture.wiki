

# Introduction to the Typal Architectural Framework
## Pattern
Typal Architectural Framework

## Purpose
The purpose of this framework is to provide a set of projects that can be used for manipulating and analyzing runtime types, i.e it is reflection oriented.  This is contrast to the [Metadata Architectural Framework](https://github.com/E01D/Architecture/wiki/Pattern:-Architectural:-Metadata) which is used for type modeling and manipulating types in assemblies.  In addition to providing reflection capabilities, the framework provides the foundations for a second runtime type system to run in parallel to the default runtime.  

## Project Structure
This project structure does use the [project level guidelines](https://github.com/E01D/Architecture/wiki/Architecture-Guidlines#project-levels) that are specified in the General Architecture Guidelines.

### Projects

The following is a list of all the projects in alphabetical order. 

* E01D.Base.Typal.Api
* E01D.Base.Typal.Attributes
* E01D.Base.Typal.Models
* E01D.Base.Typal.Models.Framework

**_Diagram To Go Here_**

#### E01D.Base.Typal.Models.Framework

The E01D.Base.Typal.Models.Framework project is the lowest level project for this collection of projects.  It just has one reference to the E01D.Base.Identification.Models due to the type [```Typed_I```](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Typal#typed_i) needing to implement the ```Id_I``` interface.  This project is exists to enable the E01D.Base.Pocos.Models project's Poco_I interface the ability to implement the [```Typed_I```](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Typal#typed_i) interface.  All Pocos are typed, meaning they specify the identifier of the typa they are associated to in memory.

#### E01D.Base.Typal.Attributes

Provides general attributes that is available across all of the E01D.Base.Typal namespace and it's sub namespaces.

#### E01D.Base.Typal.Models

Provides general low level models that is available across all of the E01D.Base.Typal namespace and it's sub namespaces.

#### E01D.Base.Typal.Api 

Provides general low level functionality that is available across all of the E01D.Base.Typal namespace and it's sub namespaces.

## Concepts

### General Concepts

#### Type

A type is the The Common Type System base class.  

### Type Definitions

#### Typed_I

```csharp
/// <summary>
/// Specifies that the object has a typa id associted with it and is identifiable.
/// </summary>
public interface Typed_I:Id_I
{
    /// <summary>
    /// Gets or sets the typa id associated with the object.
    /// </summary>
    long TypaId { get; set; }
}
```

#### Typa 

A typa is like a type but with more information.  At a minimum it has an assigned identifier that can be used to reference the type in a set of objects.  It does implement the [```Poco_I```]() interface. 

