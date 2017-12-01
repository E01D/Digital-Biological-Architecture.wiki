# Introduction
## Pattern Name
## Pattern Type

Architecture

Not a fan for foreach.  I perfer an iterator.  
# Motivations
You do not want your base framework not to depend on any collection library like System.Collections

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
