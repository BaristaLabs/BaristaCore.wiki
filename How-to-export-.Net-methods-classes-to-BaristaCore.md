There are currently a few ways of exposing native .net functionality to Barista scripts:

Creating the corresponding objects directly
-----

By using the JsValue derived objects, one can manually create the corresponding JavaScript objects

For example, within a custom Barista Module:

```C#
[BaristaModule("adder", "The answer is...")]
public class AdderModule : IBaristaModule
{
    public Task<object> ExportDefault(BaristaContext context, BaristaModuleRecord referencingModule)
    {
        var fnAdd = ctx.CreateFunction(new Func<JsObject, int, int, int>((thisObj, a, b) =>
        {
            return a + b;
        }));
        return Task.FromResult<object>(fnAdd);
    }
}
```

Output Object
----
Another other way is to export an object, BaristaCore with automatically convert the object to a JavaScript object.

``` C#
[BaristaModule("native-object", "Returns a native .net object that can be used within scripts.")]
public class NativeObjectModule : IBaristaModule
{
    public Task<object> ExportDefault(BaristaContext context, BaristaModuleRecord referencingModule)
    {
        var foo = new CarlyRae() { Name = "Kilroy" };
         return Task.FromResult<object>(foo);
    }
}
```
Types can be directly exported as well and are converted to JavaScript prototypes.



The two mentioned techniques can be combined for maximum effect. See the fetch module for an example of this.