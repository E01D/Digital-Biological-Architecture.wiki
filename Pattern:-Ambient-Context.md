# Abstract
This article discusses how and why to implement the ambient context pattern.  

# Introduction

## Pattern Name

Ambient Context

## Aliases

Object Context, Scope 

## Motivation / Forces

Tracking client and server relationship.
Who am I talking to on the other end of the call. 

Examples include the ASP.NET HttpRequest Context

The context problem helps solve four different problems.  



Providing security information to calls.  



Keeping track of transaction information.  

Minimizing changing of method parameters.  



  


# Pattern

Often times multi-threaded layered business systems, e.g. websites and exposed APIs  with business and database logic, need to have various pieces of information available throughout a server side call.  This information can include authentication, authorization, transactional state, inputs, current results and any errors generated.  Passing each these pieces of information as separate parameters in sequence of methods gets tedious really quickly.  Worse, when a new parameter needs to be introduced, all the methods that take in this state information have to be changed.  To prevent numerous parameters from being introduced, and to reduce costly refactoring, a context object can be passed around instead with all of this information organized.  Instead, all of the above information can be grouped together into one context object that then gets passed around as a single reference.    

An series of examples is useful to understand how these various constraints.  Here is an example of sequence of calls that is often found when processing a business web request:

1. Log Call
1. Authenticate
1. Authorize
1. Start Transaction
1. Do Business Work 1
1. Do Database Work 1
1. Do Business Work 2
1. Do Database Work 2
1. Stop Transaction with Commit or Rollback (any errors?)
1. Return Result

The source code located in the [sample directory](https://github.com/E01D/Architecture/tree/master/samples/E01D.Samples.Architecture.ObjectContext1) is written to process this call sequence.   The sample does not do anything other than call a series of methods to demonstrate how data has to move around from layer to layer and from system to system.  The entry point for the sample is the ```Program``` method ```Main```.  All of the logic is located in the [API folder]() and  is accessible off of the static ```X``` class using the [API pattern](https://github.com/E01D/Architecture/tree/master/samples/E01D.Samples.Architecture.ObjectContext1/Api).  All of the models, classes declaring data structures, are in the [Models folder](https://github.com/E01D/Architecture/tree/master/samples/E01D.Samples.Architecture.ObjectContext1/Models).

There are three layers to the application: Web, Business and Data. The Web layer represents the location where a web call would be first received by the system.  The entry method is ```DoWebOp```.  This method calls eight operations.  These include getting the ip address of the caller, generating a [log id]() for the call, getting the passed cookies and headers, authenticating the call, associating the  log id with the token, starting and stopping the transactions, and last making the call to the underlying business logic.  While all of the above operations are just mocked in this sample, none of the above operations are uncommon in production systems.   Therefore, it is not uncommon for all of the information collected to be needed by the business logic.  

Here now lies the problem that is faced by developers: how should all of this temporary state information be passed around?  Is it all passed in arguments?  If so, per the first set of sample code, the following method signature for Operation1 exists with four arguments. 

```csharp
        public OperationOutputData Operation1(LogId logId, List<Cookie> neededCookies, AuthenticationToken authToken, OperationInputData input)
        {
            X.Tracing.Trace(logId);

            X.Security.Authorization.Authorize(authToken);

            OperationOutputData output = DoOperation1(logId, neededCookies, input);

            return Operation2(logId, neededCookies, authToken, input, output);
        }
```

This might not seem like a lot but many more inputs could be provided in the input parameter was ungrouped.  In addition to more arguments, there would be a larger number of methods in a production system, sometimes hundreds, with many having common parameters.  This is a classic example of code smell, and the code should be changed to reduce the copy and paste redundancy.  

The above code has now been refactored.  The common arguments, logid, authentication token, and the cookies, have been refactored to now exist in the context class instead of as separate parameters.  This code can be viewed by examining [sample 2]().

```csharp
    public class Context
    {
        public LogId LogId { get; set; }
        public List<Cookie> NeededCookies { get; set; }
        public AuthenticationToken AuthToken { get; set; }
    }
```

```csharp
        public OperationOutputData Operation1(Context context, OperationInputData input)
        {
            X.Tracing.Trace(context.LogId);

            X.Security.Authorization.Authorize(context.AuthToken);

            OperationOutputData output = DoOperation1(context, input);

            return Operation2(context, input, output);
        }

        public OperationOutputData Operation2(Context context, OperationInputData input, OperationOutputData output)
        {
            X.Tracing.Trace(context.LogId);

            X.Security.Authorization.Authorize(context.AuthToken);

            DoOperation2(context, input, output);

            return output;
        }
```
If the code smell argument does not get a team on board about refactoring the methods, the dynamics of the software shop might.  At first glance, it might seem fine that all the business methods take in four to five arguments with many of the methods having parameters in common.  But it is usually not long until the requirements for the system change and another parameter needs to be added, potentially to all of the methods.  Now all of a sudden the developer team has to touch a lot of code, and potentially introduce a large number of bugs, or at least re-test a lot of code. If a context class was passed around instead only the context class, the methods obtaining the new data, and the actual final method in the chain using the new data would have to be modified.   This results in the development and testing team from having to do dramatically less work.   

The following code shows how a new piece of information can be applied to sample 2's plumbing.  These changes can be viewed by examining the code in [sample 3]().  

**Making the Context Ambient**

**Previous Ways Used Thread Local Storage**

**New Way is to use AsyncLocal to Support Async/Await Operations**

**Preventing Everything and the Kitchen Sink**

**Eanbling the presence of multiple ambient contexts**

If the first sample though used a context object, such changes to all of the business operations would be a lot more simple because a property could be added to the context object, and none of the methods that use the context object would have to be changed.  

When implementing this pattern it is important not to declare a context object with a lot of members in assemblies that are at the base of the system.  This is because it causes the base  to become a catch all library instead of just a base library due to all of the necessary classes that have to be tied to the state.  For instance, if you declare a ```Security``` section in the ```Context``` class then then that class, and possible  the ```User```, ```Role``` and ```Permission``` classes all have to be declared in the base library as well, or in a library lower than the base.

To explain this problem further, here is a architecture sample of what not to do, with the code located in the [samples directory]().

To enable the security information to move around and still have a base library that is small in size, the concept of a context host can be applied.  All of the sections of a context, (e.g. security, transactions) can be first put into their own assemblies.  Then each of the assemblies declares a context host interface.  Finally another assembly is created that references the context object, and implements all of the context host interfaces.  Then when some code needs to access the transaction.  The only reason not to do this is when speed is of absolute importance and taking the time to cast the context object to the various contexts host that declare the various properties is too great.

Here is the above code reworked  to keep the base library clean and this code is also contained in the [samples directory.]()

The argument goes that to test a piece of code that takes in a context object, an entire context has to be created.  This argument though is really only valid when testing multiple layers of code together.  

As mentioned before, this pattern should generally only be used when dealing with code that is layered.  Using context objects as arguments for library functionality causes a developer to have to create a context object just call a standard library method.  

The approach of using context hosts helps with the test ability problem by encouraging branching. 

Where do you add singletons to the discussion?  What is there argument against?  The issue with singletons is that multiple dictionary lookups have to exists and be maintained.  And often the key to the lookups has to be passed around anyway.  

## Alternatives 

Alternatives to using a context object is to use a series of singletons data stores.  But singletons generally require a key to lookup the data, which must be passed around.  The whole point of using the singletons is to prevent having to pass around a key.  Developers can choose to make the key the thread id, but with multi-threaded async code, there is no guarantee that the same thread will always be used for the entire request.  
 
## How to Apply

* Do not pass around huge objects that require a large amount of instantiation to use. 
* Should only be used when needing to pass around common information to layered calls.
* Useful in multi-threaded scenarios.

What should not happen with there use is the creation of a large declared state tree. 

Members on the state object should be declared together, as they force a large number of classes to all be in the same object.  By having a large number of members dec

Given all the methods in an application take a large state tree, then what usually happens is 

## When and When Not to Use

* Need to pass around security information
* Pass around transnational information
  * Keep a list of commit and rollback tasks


## Alternatives
* Do not use them at all
* Pass around just an long identifier 
* Store on the thread (not recommended)
* Place the context on all created objects that get passed around that need them (not recommended)

### Do not use them at all

Context objects should generally not be used for most pieces of functionality that do not involve security or database operations.  They really should only be introduced when a solution is composed of multiple layers. 

```csharp
public int Add(int a, int b)
{
     return a+b;
}
```

```csharp
public int Add(Context_I context, int a, int b)
{
     /// Do you really need to pass the context to a basic mathematical function? No.

     return a+b;
}
```

### Pass around only a long identifier

```csharp

public static void Add(long contextId, Role_I role)
{
    context = X.GetContext(contextId);
}
```

# Evobolics' Approach

The Evobolics modules do use the context pattern with the caveat that it is only used for logic and data layer classes.  All code that does not need to access transaction information, security information, or database contexts does not touch this pattern.  The context interface Context_I is declared in our base framework library so that very few objects can be added to it by default.  An interface though is used by all the methods to allow for it to be extended as necessary.  It was chosen to be passed around the logic and data layers for speed concerns.  It also allows for context like operations to exist without having to have a Inversion of Control container instigated first.  

```csharp
    public interface Context_I:Id_I
    {
        /// <summary>
        /// Gets or sets the current transaction that is associated with the context.  
        /// </summary>
        /// <remarks>
        /// This takes the place of the OpContxt_I that only had a transaction and a success flag.  The succes flag has been moved to the transaction class, as that is what it really relates too.
        /// Prior to this change, there had to be two perform op calls.
        /// </remarks>
        TransactionContext_I Transaction { get; set; }

        object SyncRoot { get; set; }

        /// <summary>
        /// Gets or sets whether this is the global / system context.
        /// </summary>
        bool IsGlobal { get; set; }
        SecurityContext_I Security { get; set; } 

        
    }
```

The following is our standard class definition for a context as of the time of writing.

```csharp
    /// <summary>
    /// Represents a context that can be passed around from one method call to the next in a layered solution.
    /// </summary>
    /// <remarks>There is a lot of debate about whether to use context objects or singletons.  It really comes down to two things: speed and how many packages you are linking.  </remarks>
    public class Context:Context_I
    {
        public long Id { get; set; }

        public object SyncRoot { get; set; } = new object();
        public bool IsGlobal { get; set; }
        public SecurityContext_I Security { get; set; } = new SecurityContext();
        
        public TransactionContext_I Transaction { get; set; }
    }
```

# References
* [Pass Around Ginormous Context Objects](http://misko.hevery.com/2008/10/27/pass-around-ginormous-context-objects/)
* [Context Object - A Design Pattern for Efficient Information Sharing across Multiple System Layers](https://www.dre.vanderbilt.edu/~schmidt/PDF/Context-Object-Pattern.pdf)
* [Iluwatar's Context Object Pattern](https://github.com/iluwatar/java-design-patterns/issues/233)
* [Core J2EE Patterns](http://corej2eepatterns.com/ContextObject.htm)
* [The Ambient Context Design Pattern in .NET](https://aabs.wordpress.com/2007/12/31/the-ambient-context-design-pattern-in-net/)
* [How to write untestable code](http://misko.hevery.com/2008/07/24/how-to-write-3v1l-untestable-code/)
* [CallContext - What are the recommendations for using this going forwards?](https://social.msdn.microsoft.com/Forums/en-US/ea21ca57-5340-439c-8ee9-f0185b5787a1/callcontext-what-are-the-recommendations-for-using-this-going-forwards?forum=async)
* [Implicit Async Context ("AsyncLocal")](http://blog.stephencleary.com/2013/04/implicit-async-context-asynclocal.html)