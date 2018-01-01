Pattern: Framework: Typal

**Type**

**Typa**

A typa is like a type but with more information.  It does implement the [```Poco_I```]() interface.

# Project Levels
* .Framework
* (no suffix)
* .All

**.Framework Projects**
These are low level projects that should have a minimal number of dependencies, if any.  They are used often to provide interfaces that other projects may reference.  They often are used to enable the projects without suffixes to reference other projects without creating circular dependencies. 

**(no suffix)**
These are the standard projects.  If they are part of a larger project scope, e.g. [Typal Architecture Pattern](https://github.com/E01D/Architecture/wiki/Pattern%3A-Framework%3A-Typal), then they should not reference any sub projects.  They can reference projects with the .Framework extension.

**.All Projects**
These projects are top level projects that can and often do reference sub projects and Framework projects.  They are meant to provide an consistent API to the entire project scope.  

Projects
* E01D.Base.Typal.Api
* E01D.Base.Typal.Attributes
* E01D.Base.Typal.Models
* E01D.Base.Typal.Models.Framework