

# Introduction to the Typal Architectural Framework
## Pattern
Typal Architectural Framework

## Purpose
The purpose of this framework is to provide a set of projects that can be used for loading, managing and editing types at runtime.
## Project Structure
This project structure does use the [project level guidelines](https://github.com/E01D/Architecture/wiki/Architecture-Guidlines#project-levels) that are specified in the General Architecture Guidelines.

# Concepts

**Type**

A type is the The Common Type System base class.  

**Typa**

A typa is like a type but with more information.  At a minimum it has an assigned identifier that can be used to reference the type in a set of objects.  It does implement the [```Poco_I```]() interface. 

Projects
* E01D.Base.Typal.Api
* E01D.Base.Typal.Attributes
* E01D.Base.Typal.Models
* E01D.Base.Typal.Models.Framework