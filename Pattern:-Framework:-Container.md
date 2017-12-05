# Introduction

## Pattern Name

Container Framework Pattern

## Aliases

There are no known aliases for this pattern.

## Pattern Type

[Level 2: Framework - Base](https://github.com/E01D/Architecture/wiki/Design-Patterns)

## Intent

Provide an architecture methodology to actors to interface with collections implementing the Container_I interface in an algorithmic general manner.

## Motivation

The framework library needs to be functional at the lowest level possible and be as simple as possible.  It is preferred that the framework library not have to implement any collections, and instead free up the collection libraries to reference the framework library.  But since there are needs for collections within the framework library, an example being storing errors on a operation result, the concept of a collection does need to be introduced into the framework.  In addition to the interface, some basic functionality for adding, removing, and enumerating through the items is useful to provide a basic working implementation.  

The second reason is the general goal of this framework to [keep models separate from the methods]() that operate on them.  When I first started coding the for-each statement seemed like a nice way to simplify a for loop.  But the compiler requires the need to have any collection implement the IEnumerable interface to use the for-each keyword.  This is a problem because the IEnumerable interface requires keeping state and defining operators to operate upon that state in the same class.  This requriement has turned me off from wanting to use the IEnumerable interface.  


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



## Attributes




```csharp
    public interface Collection_I:Id_I
    {
        
    }

    public interface Collection_I<T>: Collection_I
    {
    }
```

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
