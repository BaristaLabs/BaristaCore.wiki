BaristaCore supports server-side rendering with TSx/JSx files as it is able to transpile via TypeScript and use React, ReactDOM and ReactDOMServer.

For example:
``` C#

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

var runtimeFactory = GetRuntimeFactory();

using (var rt = runtimeFactory.CreateRuntime())
using (var ctx = rt.CreateContext())
using (ctx.Scope())
{
  var response = ctx.EvaluateTypeScriptModule<JsString>(script, true);
  Console.Writeline(response.ToString());
  //<h1>Hello, James Bond!</h1>
}
```