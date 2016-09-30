## EffectBehavior

The `EffectBehavior` is a Xamarin.Forms behavior that allows you to add an `Effect` to a control when the behavior is attached to the control, and remove the `Effect` from the control when the behavior is detached from the control.

### Parameters
You must supply two values:

* `Group` : a `string` representing the group name of the `Effect`. 
* `Name` : a `string` representing the name of the `Effect`.

### Example
In the following example, the `Group` value is the value defined by the `ResolutionGroupName` attribute of the `Effect`, and the `Name` value is the value defined by the `ExportEffect` attribute of the `Effect`:

```xaml
<Page xmlns:inf="clr-namespace:XamarinUniversity.Infrastructure;assembly=XamU.Infrastructure" ...>
	...
	<Label Text = "Label Shadow Effect">
		<Label.Behaviors>
			<inf:EffectBehavior Group="Xamarin" Name="LabelShadowEffect" />
 		</Label.Behaviors>
	</Label>
	...
</Page>
```