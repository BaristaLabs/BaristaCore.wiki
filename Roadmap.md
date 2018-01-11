
Core Functionality:
  - [X] Barista as WebAPI Middleware
    - [ ] Support configuring endpoint url
    - [ ] Configurable output formatters
    - [ ] Configurable Source File Providers (ISourceFileProvider)
	- [ ] Auto-Response marshalling based on result object type (ArrayBuffer/DataView = raw response)
	- [ ] Re-implementation of X- Header behavior (instancing, language, code location)
  - [X] .Net Core Support
  - [X] Use ChakraCore as the JavaScript Engine
    - [X] Enables ECMAScript 6+ support (classes, arrow functions, etc), and beyond.
    - [X] ES6 Promises
    - [X] ES6 Modules
    - [X] More performant script execution
	- [X] T4 Template driven generation of P/Invoke classes
	- [X] Full unit test suite surrounding managed/unmanaged interop layer
    - [ ] Debugging Support
	- [ ] Time-Travel Debugging Support
  - [X] Cross-Platform Support
    - [X] Provide Pre-built ChakraCore.dll binaries for 3 platforms
    - [X] Provide an automatic way for the .dll to be specified.
  - [ ] High-Level Object Model around ChakraCore
  - [ ] Automatic TypeScript transpilation
  - [ ] Built-in Swagger/Apiary API mocks, ability to implement.
  - [ ] Provide for WASM support, allowing *any* front-end language to be used (so long as there's a WASM compiler)
	- [ ] Have Fiddle provide automatic WASM compilation for a variety of languages.

New Services:
 - [ ] Define 'apps' as logical containers of files
   - [ ] Bundles can be enabled/disabled on a per-app basis
   - [ ] Source file providers can be defined and configured on a per-app basis
   - [ ] Define environment-variables per app.
   - [ ] Apps automatically include metrics.
   - [ ] More app-centric services, index, secure key store, etc...
 - [ ] Built-In Scheduling via Quartz.Net
 - [ ] Built-In Lucene.Net 4.8 Support (Lucene .Net Core Support forthcoming)
 - [ ] Global Bundle Management Service
 - [ ] Support multi-tenancy in cloud environments. (https://xxx/{user}/{app}/???)

Bundle re-implmentation
 - [ ] http/request
 - [ ] SharePoint
 - [ ] Lucene
 - [ ] Azure
 - [ ] Scraping
 - [ ] PDF Generation
 - [ ] Local Automation
 - [ ] Legacy Bundles (for compatibility)
 - [ ] ...

New extensibility support:
 - [ ] ISourceFileProvider Allows implementations of external stores to be used
   - require(...) now supports webpack-like syntax to use external file stores for instance:
   ``` javascript
   const foo = require('github:myrepo!'/foo.js);
   ```
 - [ ] API Wrappers generated via T4 templates to minimize LoE when exposing existing APIs to BaristaCore

Fiddle Improvements:
 - [ ] Provide Fiddle as WebAPI Middleware
 - [ ] Monaco Editor based
 - [ ] Develop as a PWA for offline/local dev.
 - [ ] Use webpack for bundling/minification
   - [ ] Seperate node.js based environment for actually developing BaristaFiddle
 - [ ] Support UI/UX around new services
   - [ ] Apps
   - [ ] Scheduling/Cron
   - [ ] ...
 - [ ] TypeScript syntax support
 - [ ] Provide better 'save' support via SourceFileProviders
 - [ ] Debugging support
 - [ ] Time-Travel Debugging Support

BaristaServer-SharePoint
 - [ ] SP2016 Deployment Scripts
 - [ ] Less dependency on SharePoint-level services (Farm Property Bag, et. al.)
 - [ ] Promote Barista Search Index (Lucene.Net 4.8) to be a stand-alone service application

Documentation
 - [x] Barista Site (baristalabs.io)
   - [ ] Update with BaristaCore
 - [ ] BaristaCore Docs (Github Wiki)

Distribution (BaristaCore.Common)
 - [X] NuGet (Pre-release)
 
Distribution (BaristaServer)
 - [ ] Chocolatey
 - [ ] Brew
 - [ ] Apt-Get

Continuous Integration
 - [X] Automated Cross-Platform builds w/ Unit Tests
  - [X] Windows
  - [X] Linux
  - [X] macOS
 - [ ] Automated Releases
  - [ ] NuGet
  - [ ] Chocolatey
  - [ ] Apt-Get
  - [ ] Brew
