## XamUInfrastructure

The `XamUInfrastructure` static class provides methods to initialize all the service implementations and the service locator or IoC container.

### Properties
* `ServiceLocator` : retrieves the [IDependencyService](IDependencyService) being used in the app.

### Methods
* `Init` : initializes and registers all the services in the library. This includes [IMessageVisualizerService](IMessageVisualizerService), [INavigationService](INavigationService) and [IDependencyService](IDependencyService).

### Example

```csharp
public class App : Application
{
   public App()
   {
      IDependencyService ds = XamUInfrastructure.Init();
      ds.Register<MainViewModel>();
      MainPage = new NavigationPage(new MainPage());
   }
}
```

# Changing the Service Locator
By default, the library uses the static `DependencyService` built into Xamarin.Forms. However, you can change this by supplying a different implementation of the `IDependencyService` abstraction to the `XamUInfrastructure.Init()` method. For example, you could wrap the [Unity Container](https://www.nuget.org/packages/Unity/).

First, turn it into a `IDependencyService`:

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

Then, pass your implementation into the `Init` method:

```csharp
// Setup Unity
var container = new UnityWrapper(new UnityContainer());

// Initialize our services - pass in the container we want to use
IDependencyService ds = XamarinUniversity.Services.XamUInfrastructure.Init(container);
ds.Register<MainViewModel>();
ds.Register<ISomeOtherService, SomeImplementation>();
...
```
