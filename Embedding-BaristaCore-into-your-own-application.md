There are times where providing a scripting capability within an application is needed, the BaristaCore.Common NuGet package is perfect for these use cases.

1. Add the ```Microsoft.Extensions.DependencyInjection``` NuGet package
2. Add the ```BaristaLabs.BaristaCore.Common``` NuGet package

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