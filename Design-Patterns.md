# Patterns

This article outlines the various patterns that are discussed in this architecture wiki.  They are broken down into two broad categories.  The first set are general patterns that can be applied across most solutions.  These are the patterns that are most talked about in literature today.  The second set are framework patterns which are used to provide a solid basis for building evolvable systems.  While the .NET framework provides a lot of general libraries, through experience, a slightly more solid and adaptable foundation is needed to build enterprise ready systems. 

## Level 1 - General Patterns
  * Creational Patterns
    * [Abstract Factory](https://github.com/E01D/Architecture/wiki/Pattern:-Abstract-Factory)
    * [Builder](https://github.com/E01D/Architecture/wiki/Pattern:-Builder)
    * [Factory Method]()
    * [Prototype]()
    * [Singleton]()
  * Behavioral Patterns
    * Chain of Responsibility
    * Command
    * Interpreter
    * Iterator
    * Mediator
    * Memento
    * Observer
    * State
    * Strategy
    * Template Method
    * Visitor
  * Structural Patterns - Patterns dealing with the structural composition of classes
    * Adapter
    * Bridge
    * Composite
    * Decorator
    * Facade
    * Flyweight
    * Proxy
    * [Context Object](https://github.com/E01D/Architecture/wiki/Pattern:-Context-Objects)
    * Id 
    * Poco
## Level 2 - Base Patterns
  * Base
    * [Container](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Container)
    * [Contextual](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Contextual)
    * [Equality](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Equality)
    * [Framework](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Framework)
    * [Hash-coding](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Hashcoding)
    * [Identification](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Identification)
    * [Setting](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Setting)
    * [Transactional](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Transactional)
    * [Typal](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Typal)
* ACID
* BASE

* Thread Local Storage (TLS)
* Teolerant Reader 
* Twin
* Value-Object
* Visitor
* Logic API Pattern
* Data API Pattern

## Level 3 - System Patterns

Level three patterns build upon the first and second level of patterns.  These patterns are generally composed of much larger libraries and provide broad functionality.  

The Cli and Clr patterns complement each other, with the former being design oriented and the latter being more runtime oriented.

* Cli
  * Metadata
    * Conceptual
    * Physical
    * Structural
    * [Semantics](https://github.com/E01D/Architecture/wiki/Cli-Semantic-Metadata)
* Clr
  * Reflection
    * Typal
# References

* [Iluwatar's Java Design Patterns](https://github.com/iluwatar/java-design-patterns)