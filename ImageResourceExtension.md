## ImageResourceExtension

The `ImageResourceExtension` markup extension lets XAML access images stored as [embedded resources](https://msdn.microsoft.com/en-us/library/e2c9s1d7(v=vs.100).aspx). When used, it locates and reads an embedded resource and returns an `ImageSource`.

### Properties

* `AssemblyResolverType` : the `System.Type` of a class contained in the same assembly as the embedded resource. If not set, this defaults to the assembly your `App` class is defined in.

* `Source` : the string-based ResourceID for the embedded resource. This is commonly the full namespace + path + name. This is the default value for the markup extension.

### Example

```xaml
  <Image Source="{inf:ImageResource SmallLogo}" ... />
```
