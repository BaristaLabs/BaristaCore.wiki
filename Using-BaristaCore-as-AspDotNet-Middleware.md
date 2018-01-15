BaristaCore ships with AspNetCore middleware that allows an existing web app to expose run-time scripting functionality. 

To use BaristaCore middleware in a Web Application:

1) Add the NuGet BaristaCore ASP.Net Core package

```
Install-Package BaristaCore.AspNetCore
```

2) Within startup.cs, register the BaristaCore DI and Middleware, for instance:
``` C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddBaristaCore();

    services.AddMvc();
}
```
``` C#
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
   if (env.IsDevelopment())
   {
     app.UseDeveloperExceptionPage();
   }
   app.UseBaristaCore();
   app.UseMvc();
}
```

At this point, any request to http://\<yoursite\>/api/barista/{*path} will be routed through the barista middleware. Using the GitHub raw content url as a BaseUrl, any path supplied will be fetched from Github, and if JavaScript, TypeScript, tsx or jsx, will be evaluated through Barista.

For instance,
http://\<yoursite\>/api/barista/BaristaLabs/curly-octo-umbrella/master/jamesbond.tsx

will retrieve, from Github, the raw content located [here](https://github.com/BaristaLabs/curly-octo-umbrella/blob/master/jamesbond.tsx), transpile the ts into javascript, import react, react-dom-server and output the results as a string.

Full control of the response can be obtained by importing the 'barista-context' built-in module, allowing one to hand-craft the response, as shown in this example:

``` JS
import barista from 'barista-context';
import teapot from './teapot.txt';

var response = new barista.response();

response.statusCode = 418;
response.statusDescription = "I'M A TEAPOT"
response.body = teapot;

export default response;
```

Custom routes can be created, and just like with BaristaCore in a console application, additional dotnet native modules can be exposed and imported and used by JavaScript code.
