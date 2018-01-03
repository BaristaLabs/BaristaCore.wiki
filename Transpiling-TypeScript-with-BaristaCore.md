The BaristaCore Extensions library includes Microsoft's TypeScript compiler, which makes it easy to transpile TypeScript to JavaScript, or even execute TypeScript directly.

Transpiling TypeScript to JavaScript
-----
You can use the transpiler directly by simply calling it:

``` C#
using BaristaLabs.BaristaCore;
using System;
```
``` C#
var transpiledCode = TypeScriptTranspiler.Default.Transpile(@"
class Animal {
    constructor(public name) { }
    move(meters) {
        console.log(this.name + "" moved "" + meters + ""m."");
    }
    }

    class Snake extends Animal
    {
        move() {
            console.log(""Slithering..."");
            super.move(5);
        }
    }

    class Horse extends Animal
    {
        move() {
            console.log(""Galloping..."");
            super.move(45);
        }
    }

    var sam = new Snake(""Sammy the Python"")
var tom: Animal = new Horse(""Tommy the Palomino"")

sam.move()
tom.move(34)
").GetAwaiter().GetResult();
Console.WriteLine(transpiledCode);
```

You'll notice that the above produces exactly the same code. Well, because by default the transpiler targets ESNext, which the above code adheres to.

Simply pass the target ES version you'd like to target as part of the options.

Executing TypeScript modules
-----

An extension method provides the capability of executing typescript directly.
``` C#
using BaristaLabs.BaristaCore;
using BaristaLabs.BaristaCore.Extensions;
using Microsoft.Extensions.DependencyInjection;
```

``` C#
var serviceCollection = new ServiceCollection();
serviceCollection.AddBaristaCore();

var provider = serviceCollection.BuildServiceProvider();
var baristaRuntimeFactory = provider.GetRequiredService<IBaristaRuntimeFactory>();

var script = @"
import React from 'react';
import ReactDOMServer from 'react-dom-server';

function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}

var result = getGreeting({ firstName: 'James', lastName: 'Bond'});

export default ReactDOMServer.renderToStaticMarkup(result);
";

using (var rt = baristaRuntimeFactory.CreateRuntime())
using (var ctx = rt.CreateContext())
using (ctx.Scope())
{
     var response = ctx.EvaluateTypeScriptModule(script, true);
     Assert.Equal("<h1>Hello, James Bond!</h1>", response.ToString());
}
```