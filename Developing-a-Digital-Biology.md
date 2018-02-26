# Introduction
The computer systems on movie Jurassic Park were visually inspiring in their complexity.  The ability to see all the modules of a system and turn them on and off from a central control program.  This complexity pales though to the complexity that exists within a single living cell.  

## Runtime Systems
A runtime system is a collection of functionality that provides software execution services.  The services can include configuration management, type systems, type checking, code verification, garbage collection, code execution and more.  Runtimes systems are developed here to enable software systems that examine their own code, execute their own code, and provide a research tool for other projects that are wanting to implement a runtime. The current architecture supports the development of two runtimes: Dotnet and Digicella.  In theory, the plan down the road is to enable these runtimes to be compiled to native code to enable C# code to execute on C# code by way of the COSMOS compilers.

## Subsystems

* Configuration and Setting Management
* Id Generation and Management
* Type System
* Object Creation
* Code Execution
* Garbage Collection
* Code Verification

## History

### Traditional

At first runtimes were systems that were used by operating systems to execute machine indepdent code.  

### Modern Outlook

Now that programs have become more complex and need dynamic type information to run successfully the concept of a runtime is morphying too.  Borrowing from a cell, a more modern definition of a runtime is a collection of software execution services that provides base functionality for a software program to execute.  

The services that were not part of the runtime, like identifier management, type management, inversion of control are becoming part of the runtime to allow library services to take a runtime instance in as an argument.  This allows for systems like CSV parsing to not be directly tied to global variables, but can consume the global runtime instances if no other instance is used.  CSV file parsing uses a runtime to provide it with type information so it can map columns in a file with records.  Other systems like json object mapping, object databases, SQL generators, object to relationship mappers also use dynamic type information and need the capabilities of runtime to provide basic functionality support.

# Api Calls and Execution Model for a Digital Biology

It is important to understand how to structure the methods and execution graph before diving into how to build the functionality that needs to be developed to create a digital biology.  This system makes a strong effort to keep methods and the models they act upon separate from each other.  This is to enable the ability for the methods and the state to be separate swapped out a runtime with constraining the other.  For instance a developer should be able to upgrade a model and add a new property without having to touch the wired up execution model.  Conversely, a method should be able to exchanged without having to touch all the models that particular method.  

The first way this separation of method and state can be accomplished is through the use of static classes that have unique names that hold onto an api instance. For example, if a developer wanted to log an error the developer could just write the following line of code:

```csharp
XLog.LogException(exception);
```

This line of code accesses a static class named ```XLog```, which would have a method named ```LogException()```.  The code for this static class would look like following:

```csharp
public static class XLog
{
   public static LogEntry_I LogException(System.Exception exception)
   { 
      // code goes here.  
   }
}
```

Now if the static method contained the code, there would be no way to swap out the functionality at runtime.  One solution found to this problem is to then have the static method host a static property named ```Api``` where the actual implementation can be housed.  The result is that the static class just acts as a conduit for any method calls it hosts and as a state holder for the Api.  Because this pattern is so useful, this architecture calls these statics claseses a domain, not to be confused with an internet domain.  


```csharp
public static class XLog
{
   public static LogApi_I Api {get; set;} = new LogApi();

   public static LogEntry_I LogException(System.Exception exception)
   { 
      return Api.LogException(exception);
   }
}
```

In practice this method of coding has worked well and the only annoying part is that it takes a few extra characters to specify a method name as you have to say XLog.Api.LogException(logger, exception) to log an exception with a logger instead of logger.LogException(exception).  The later can be accomplised though with an extension method that ties back to the domain. 

 ```csharp
public static class LoggerExts
{
   public static LogEntry_I LogException(this Logger_I logger, System.Exception exception)
   { 
      return XLog.Api.LogException(logger, exception);
   }
}
```
This could be generally acceptable for low level framework level code like collections and logging or for applications whose functionality is generally static.  Think about it for a moment, does the framework code that a developer use really ever change during execution?  Or for a business application, does the logic for a business formula change?  Not really.  Thus this method can generally work out well.  

The drawback to this method is that just one version of an api can exist at at time.  But for dynamic systems where different copies of the same method need to be able to co-exist simultaneously, and possibly compete, this constraint is unacceptable.


The alternative to this method is to have the models be tied functionality grouping. Before the entry point was a static class.  In the example above this was ```XLog```.  XLog can be substitued for a variable housing a model state that needs to be acted upon.

```XLog.``` transtions to ```model.```




At the same time we want to be able to have the ability to call It is important to understand how api calls are declared and managed.  

Framework Level of Calls
* Logging
* Tracing
* Debugging
* Framework State - is a debugger attached, 
* Console access - there is just one default console

XKernel.GetPlasmFor(someObject)

Conceptually, a developer needs to be able to call the following commands in component level code:
XLog.LogError()
XLog.LogWarning();
XLog.Log

Given there is just one logging api active, then its possible to call a 


Difference now is that I can call 
framework.LogError();


* framework.Api.Objectal.Create()
* framework.Api.Logging.
* framework.Api.Collections
* framework.Api.Net
* framework.Api.IO
* environment.Api.Identification.
* environment.Api.Typal.
* environment.Api.
* runtime.Api.

```{plasmObject}.{Api()}.{globalObjectMethodCarrier}.{PlasmObjectMethod(plasmObject)}```

# Fundamental Base Libraries

These are the libraries that are needed to build the fundamental algorithms.  Many of these libraries are redesigns of [Microsoft .NET Core libraries.](https://github.com/dotnet/corefx)

## Collections

## IO

## Net 

# Digital Biology Base Libraries

These are the libraries that enable environmental and runtime based code execution.

## Booting

The booting libraries contains functionality related to both environmental booting and runtime booting.  Because of this duality, it was decided that this functionality should be separated from both the environmental libraries and the runtime libraries.

# Environmental Based Execution



## Environmental Systems

A runtime does not come into existence.  There are a series of systems that created along the way to faciliate the formation of a runtime.  

* Logging (Fundamental)
* Object Creation
* Contextual 
* Id Generation

The solutional placement in of these early systems into the ```E01D.Base.Cl.Infrastructure``` was considered but ultimately rejected.  These systems can exist outside of the common language infrastructure even if they can be used and be part of the common language infrastructure specification. 



### Logging (Fundamental Version)

One of the very early systems, if not the earliest to exist is the logging system.  This system provides the ability for all other systems activities to be tracked. 

### Object Creation

The purpose of the object creation system is to establish a central pipeline for all object creation as early as possible in the program's execution.  This way any request for an instance can be directed by logic and not just fulfilled by the underlying runtime through a constructor invocation.  This system just needs an instance of an object factory to work, not even the contextual system.

### Contextual System

### Id Generation

## Environmental Booting

## Migrating to Runtime / Cellular Execution

It was conceived that these systems are really components of a runtime and should not exist separately on there own.  But this thought was dismissed over time, as it is possible to use these services without the need of a runtime.  There is no need to make it hard for simple programs to exist, given it is sufficient for these simple programs to use a single collective shared global state. With this said, it should be possible to enable the programming environment to move past the constraint of a single global state if the programming need arises; otherwise the usefulness of the collection of libraries is severely limited.

Unfortunately though, global state comes with the limitation there can only be one instance of that state.  This can constrain a developer, as it prevents the creation of duplicate copies of early system state for reusable components.  For instance, if a comma separated value (CSV) reader need to configure its types, if exclusively using global state, then each reader would use the same underlying type system and identifier systems.  Given you might want to configure the types and object creation differently for one reader than another, having them dependent upon the same global type system is constraining.  

To move beyond global state while still providing the flexibility that these early systems can provide a developer,  developmental enveloping process was conceived.  Inspired by nature's creation of a cell from a collective group of [chemotons](https://en.wikipedia.org/wiki/Chemoton) (i.e. global pathways),  the states of the early system instances can be grouped under a single default runtime.  This initial runtime becomes effectively the first proto-cell. 

# Runtime Based Execution

## Booting (Runtime Development)

The boot process is a developmental process where individual systems get incorporated into a runtime.  There are stand alone systems like object creation and id generation that exists prior to a runtime being in existence.  But when a runtime does come into existence, these simple systems need to become part of default runtime.  For most systems, other than low end object generation, they need a state to work.  This state is provided by a contextual system.  The contextual system can be thought of as an environment where instances of objects exist.  Each instance can be requested based upon type.  When a runtime is developing, it absorbs these objects that exist in the context and uses them for its own.  If necessary it can switch them out for different copies.  TBC.



