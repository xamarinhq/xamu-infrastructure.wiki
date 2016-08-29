## IDependencyService

The `IDependencyService` interface is a simple representation of a Service Locator.

### Methods

* `Get<T>` : returns a `T` object.

```csharp
/// <summary>
/// Interface to wrap a ServiceLocator
/// </summary>
public interface IDependencyService
{
    /// <summary>
    /// Retrieve a specific implementation from the locator.
    /// </summary>
    /// <typeparam name="T">Type to look for</typeparam>
    T Get<T>() where T : class;
}
```