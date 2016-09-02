## IDependencyService

The `IDependencyService` interface is a simple representation of a Service Locator. The library provides a default implementation ([DependencyServiceWrapper](DependencyServiceWrapper) which wraps the Xamarin.Forms static `DependencyService`. However you can create your own and register it through the `XamUInfrastructure.Init` method.

### Methods

* `Get<T>` : returns a `T` object.
* `Register<T> : registers a `T` object.
* `Register<T,TImpl> : registers a `TImpl` object as a `T` abstraction.

### Example

Here is a sample implementation that wraps the Microsoft Unity container:

```csharp
public class UnityWrapper : IDependencyService
{
    UnityContainer container;

    public UnityWrapper(UnityContainer container)
    {
       this.container = container;
    }

    public T Get<T>() where T : class
    {
        return container.Resolve<T>();
    }

    public void Register<T> () where T : class, new()
    {
        container.RegisterType<T>();
    }

    public void Register<T, TImpl> () 
        where T : class
        where TImpl : class, T, new()
    {
        container.RegisterType<T,TImpl>();
    }
}
```