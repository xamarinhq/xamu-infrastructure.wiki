## NotBooleanConverter

This value converter takes a boolean as input and returns the inverse (true -> false and false -> true).

It can be declared inline with a binding as a markup extension, or in resources to be shared.

### Example

```xaml
<Label Text="You see me" x:Name="firstLabel" />
<Label Text="Or me." 
       IsVisible="{Binding IsVisible, 
               Source={x:Reference firstLabel}, 
               Converter={cvt:NotBooleanConverter}}" />
```