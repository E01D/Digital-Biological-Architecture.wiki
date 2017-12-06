# Introduction

## Pattern Name

Container Framework Pattern

## Aliases

There are no known aliases for this pattern.

## Pattern Type

[Level 2: Framework - Base](https://github.com/E01D/Architecture/wiki/Design-Patterns)

## Intent

Provides a way for code to interface with collections in an algorithmicly agnostic manner.

## Motivation

The framework library needs to be functional at the lowest level possible and be as simple as possible.  It is preferred that the framework library not have to implement any collections, and instead free up the collection libraries to reference the framework library.  But since there are needs for collections within the framework library, an example being storing errors within a result, the concept of a "collection of objects" does need to be introduced into the framework.  The most simple type of collection is just group of things in a container.  The container pattern supports a minimmal number of methods to allow for contains to be added, removed, and enumerated through.

The second reason for the use of this pattern is to enable the framework to [keep models separate from the methods]() that operate on them.  At first glance, the for-each statement seemed like a nice way to simplify a for loop.  But the compiler requires the need to have any collection implement the IEnumerable interface to use the for-each keyword.  This is a problem because the IEnumerable interface requires keeping state and defining operators to operate upon that state in the same class.  Thus, to enable collections to still be generally enumerable without the use of the IEnumerable interface, this pattern was created.  

Using this method is by no means the fastest way to access a collection, but it does provide overall general way to access all the collections that implement this pattern.  It is the future goal of this framework to be able to analyze implementing assemblies on load and dynamically inject faster ways of performing the enumeration.    

# Pattern

## Container_I Interface

```csharp

    public interface Container_I:Typed_I
    {
        
    }

    public interface Container_I<T>: Container_I
    {

    }
```

## Container Attributes

## Method Interface
The pattern's "interface" dictates four major methods should be implemented by the container pattern.  
### Add

This method should add an item to the container.

```csharp
container.Add<T>(T obj)
```


### Enumerate



```csharp
container.Enumerate<T>(T obj, Action<T> action)
```

### Foreach

This is here only to make code more readable.   When this method called, it should do the same as the Enumerate method.

```csharp
container.Foreach<T>(T obj, Action<T> action)
```

### Remove

This method should remove the object if it exists in the container.

```csharp
container.Remove<T>(T obj)
```

# Evobolics' Implementation

## Model Interface

All collections that want to participate in this pattern should explicitly implement the `Root.Coding.Code.Framework.E01D.Containers.Container_I` interface. 

```csharp
    public interface Container_I:Typed_I
    {
        
    }

    public interface Container_I<T>: Container_I
    {
    }
```

## Domains

### The X Domain

The standard static class X contains four methods that are mapped to a implementation of the `ContainerApi_I`.  

Using these methods it is possible to enumerate through a collection with just a simple call to X.Enumerate().
```csharp
X.Enumerate(collection, action);
```

### The XContainers Domain


## Api

## Attributes



## Extension Methods

The quickest way to access the 


```csharp
    /// <summary>
    /// Extends the Collection_I interface and exposes extermely low level collection dynamics to the code base without locking in the codebase to an implementation.
    /// </summary>
    public static class CollectionExts
    {
        /// <summary>
        /// Adds the object to the collection.  
        /// </summary>
        /// <remarks>It is up to the collection implementation to determine how this is done.  This method should be used for business logic and not for low level collection access.</remarks>
        public static AddResult_I<T> Add<T>(this Collection_I collection, T objectToAdd)
        {
            return X.Instance.Collections.Add<T>(collection, objectToAdd);
        }

        /// <summary>
        /// Iterates through all the items in the collection and attempts to cast the items to the type T.  This is an alternative to supporting the for-each statement.
        /// </summary>
        public static void Iterate(this Collection_I collection, Action<object> action)
        {
            X.Instance.Collections.Iterate(collection, action);
        }

        /// <summary>
        /// Iterates through all the items in the collection and attempts to cast the items to the type T.  This is an alternative to supporting the for-each statement.
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="collection"></param>
        /// <param name="action"></param>
        public static void Iterate<T>(this Collection_I<T> collection, Action<T> action)
        {
            X.Instance.Collections.Iterate(collection, action);
        }

        /// <summary>
        /// Removes the object from the collection.  
        /// </summary>
        /// <remarks>It is up to the collection implementation to determine how this is done.  This method should be used for business logic and not for low level collection access.</remarks>
        /// <typeparam name="T"></typeparam>
        /// <param name="collection"></param>
        /// <param name="objectToRemove"></param>
        public static RemoveResult_I<T> Remove<T>(this Collection_I collection, T objectToRemove)
        {
            return X.Instance.Collections.Remove(collection, objectToRemove);
        }
    }
```

```csharp

```
## Collections Implementing this Pattern