Below are the definitions that are used by this architecture.  Where appropriate, examples of the concepts are provided in code to demonstrate the concept.

[**API**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) - A stateless object, that is an application programmer interface (API) that contains a series of methods and properties containing referring to child APIs.

[**Domain**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Domain) - A domain is a static class that acts as a singleton and provides quick access to a single instance of an API and its associated child APIs. A domains is more formally called an 'API Domain' when needing to distinguish it from web domains. 

[**Fluent**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Fluent) - A fluent, more formally a fluent API, is a transitive object that is an API that is tied to a particular instance of model.

```csharp
public abstract class Fluent<T>:Fluent_I<T>
{
    public T Model { get; set; }
}

public class CollectionFluent:Fluent<object>, CollectionFluent_I
{

}
```

**Fluent Hub** - A static class that contains extension methods that extend plasms and provide fluents via fluent taps.

[**Fluent Tap**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Fluent-Tap) - A static class that is used to provide instances of a fluent quickly without the aide of a dictionary.

[**Model**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Model) - An object that contains state and no methods or other functional members.
```csharp
public class LogEntry:LogEntry_I
{
    public string CallerMemberName { get; set; }

    public string CallerFilePath { get; set; }

    public int CallerLineNumber { get; set; }

    ...
}
```
*Figure* - Above is an example of a class that is model.  Notice the class only declares properties (and possibly fields)

**Extension** - An static class containing methods that enable a model to reference functionality pertaining to the model without having to access the functionality through an api tree.

[**Obj**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Obj) - An Obj is a model or api associated with a plasm.

```csharp
public interface Obj_I
{
    Plasm_I Plasm { get; }
}
```

[**Plasm**](https://github.com/E01D/Digital-Biological-Architecture/wiki/Plasm) - A plasm is a model representing a scoped container that has state and is associated with a collection of apis.