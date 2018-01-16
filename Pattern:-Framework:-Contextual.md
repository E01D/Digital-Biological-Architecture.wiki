Pattern: Framework: Contextual

This pattern is an extension of the [context object pattern](https://github.com/E01D/Architecture/wiki/Pattern:-Context-Objects)

The E01D.Framework project provides the base interface

```csharp
    public interface Context_I:Id_I
    {
        object SyncRoot { get; set; }
    }
```
This project takes a mixed view on the context objects pattern/anti-pattern.  By design the only member the Context_I interface declares is the syncroot.  With a context object, it is easy for developers to keep adding on additional sub trees.  

E01D project supplies the default context class that implements the context hosts together.

# Global Ambient Context

## Global Context Object

### Host / Context Pattern

Note the context system does not implement the context pattern.  Instead all of its storage is allocated statically one the type ```ContextualGlobals```

## Global Contexts

# Local Context