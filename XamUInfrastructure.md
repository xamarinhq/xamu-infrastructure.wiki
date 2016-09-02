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