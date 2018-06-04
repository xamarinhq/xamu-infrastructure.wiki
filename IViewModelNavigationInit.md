# IViewModelNavigationInit
The `IViewModelNavigationInit` interface is used to provide an method-based initialization when a view model is about to be used by a `Page`. This interface should be implemented by the view model and is invoked by the `FormsNavigationPageService` when the `NavigateAsync` and `PushModalAsync` methods are utilized.

> *Note*: The navigation service will call this implementation (if present) on whatever view model is used by the `Page`. This can be the `state` parameter passed in (which is assigned as the view model), or it can be a view model created by the `Page` and associated to the `BindingContext` in the constructor of the `Page`.

It has a single method: `InitializeAsync` which takes the following form:

```csharp
Task IntializeAsync(object stateParameter);
```

This is called _before_ the `Page` is navigated to, and `after` the ViewModel has been assigned as the `BindingContext` for the `Page`. It allows for asynchronous initialization and will be `awaited` prior to performing the navigation.