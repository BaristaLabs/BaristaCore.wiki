There are times where providing a scripting capability within an application is needed, the BaristaLabs.BaristaCore.Common NuGet package is perfect for these use cases.

To use BaristaCore in a console application:
---

Create a new .Net Standard or Framework >4.6.1 console application.
In the package manager console add required Packages:

```
Install-Package Microsoft.Extensions.DependencyInjection
Install-Package BaristaLabs.BaristaCore.ChakraCore
Install-Package BaristaLabs.BaristaCore.Common 
```

Initialize DI and use BaristaCore!

``` C#
using BaristaLabs.BaristaCore;
using BaristaLabs.BaristaCore.Extensions;
using Microsoft.Extensions.DependencyInjection;
using System;
```

``` C#
var serviceCollection = new ServiceCollection();
serviceCollection.AddBaristaCore();

var provider = serviceCollection.BuildServiceProvider();
var baristaRuntimeFactory = provider.GetRequiredService<IBaristaRuntimeFactory>();

using (var rt = baristaRuntimeFactory.CreateRuntime())
{
  using (var ctx = rt.CreateContext())
  {
    var result = ctx.EvaluateModule("export default 6*7");
    Console.WriteLine(result.ToString());
  }
}
```

You can pass JavaScript strings to EvaluateModule and they will be evaluated in a sandboxed JavaScript environment.

Providing Native .Net functionality to your Barista Scripts
---
If you'd like to expose your own native .Net Core functionality to your scripts, start by adding a class that implements IModuleLoader and register an IBaristaModuleLoader that can locate your class.

For instance:

Create a class that implements IBaristaModule
``` C#
public class MyModule : IBaristaModule
{
  public string Name => "My";

  public string Description => "My Awesome Module";

  public Task<object> ExportDefault(BaristaContext context, BaristaModuleRecord referencingModule)
  {
    return Task.FromResult<object>("Kilroy was here");
  }
}
```

Register it with an IBaristaModuleLoader
``` C#
var moduleLoader = new InMemoryModuleLoader();
moduleLoader.RegisterModule(new MyModule());
serviceCollection.AddSingleton<IBaristaModuleLoader>(moduleLoader);
```

And now you can use your module from Barista Scripts

``` C#
using (var rt = baristaRuntimeFactory.CreateRuntime())
{
  using (var ctx = rt.CreateContext())
  {
    var result = ctx.EvaluateModule("import kilroy from 'MyModule'; export default kilroy + ' today.';");
    Console.WriteLine(result.ToString());
  }
}
```

There are a number of built-in implementations of IBaristaModule and IBaristaModuleLoader, but feel free to create your own! 