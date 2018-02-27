A fluent, more formally a fluent API, is a transitive class that is an API that is tied to a particular instance of model.

```csharp
public abstract class Fluent<T>:Fluent_I<T>
{
    public T Model { get; set; }
}

public class CollectionFluent:Fluent<object>, CollectionFluent_I
{

}
```