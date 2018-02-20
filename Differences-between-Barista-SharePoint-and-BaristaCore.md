BaristaCore improves upon barista-sharepoint by decoupling SharePoint from the equation, allowing Barista to execute as a standalone script sandbox including within .Net WebAPI middleware.

In addition, Barista has been rewritten to use the ChakraCore Engine within .Net Core to allow Barista to execute in cross-platform environments.

 - Barista as generic script sandbox
 - dotnet Core Support
 - Underlying JavaScript engine, Jurassic, replaced with ChakraCore - enabling really fast JavaScript and ESNext language features.
 - require(xxx) 'bundles' replaced with standard ECMAScript6+ modules (import/export, dynamic imports)
 - &c= query string has been replaced in favor of &Barista-Code-Url
 - Executing code dynamically through query/header/form has been removed - code must be sourced
 - Cross-Platform (Windows/OSx/Linux) Support
 - New features and services.
 - Better documentation and distribution.

 Other players in the serverless service app space that have sprung up in the past few years include:


 - AWS Lambda
 - Azure Functions
 - Auth0 WebTask
 - iron.io
 - Hyperdev
 - ...

 However, each of the solutions above are closed-source cloud implementations. BaristaCore lets you have the same types of flexibility as the above, but within your own datacenter.
