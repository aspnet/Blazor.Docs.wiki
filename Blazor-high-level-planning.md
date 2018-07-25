# Outline

This is a planning outline. These haven't been strictly ordered. Not everything in the outline is available at this time. 

* [x] Blazor (landing page)
* [x] Get started
* [x] Build your first Blazor app
* [x] Introduction to Blazor
  * [ ] Advanced Blazor concepts (advanced technical content)
  * [x] FAQ
* [x] Blazor components
  - [x] Component classes
  - [x] Using components
  - [x] Component parameters
  - [x] Child content
  - [x] Data binding
  - [x] Event handling
  - [x] Lifecycle methods
  - [x] Component disposal with IDisposable
  - [x] Routing
  - [x] Route parameters
  - [x] JavaScript/TypeScript interop
  - [x] Razor support
  - [ ] Server-side rendering in code
  - [ ] Base class for a "code-behind" experience
  - [ ] Render fragments
  - [ ] Built-in Blazor components (?)
* [ ] Routing (including NavLink)
* [ ] Component libraries
* [ ] Calling web APIs from Blazor
  - [ ] HttpClient
  - [ ] JSON helpers
  - [ ] Setting fetch arguments for the request (see https://github.com/aspnet/Blazor/pull/399#issuecomment-377193365)
  - [ ] Cross-origin requests
* [ ] Logging
* [x] Blazor layouts
  - [x] Defining layouts
  - [x] Using layouts
* [x] Dependency injection in Blazor
  - [x] Configuring services
  - [x] Resolving services
  - [x] Built-in services
* [ ] Blazor app and component life cycle (include StateHasChanged)
* [ ] JavaScript and TypeScript interop in Blazor (e.g., https://github.com/aspnet/Blazor/issues/348)
* [ ] Blazor app and session state (https://github.com/aspnet/Blazor/pull/205)
* [ ] Test and debug Blazor apps
  - [ ] Blazor development-time testing ([live reloading \#193](https://github.com/aspnet/Blazor/pull/193))
  - [ ] Blazor unit testing
* [ ] Blazor data access
* [ ] Blazor security
* [ ] Blazor performance
* [ ] Blazor analytics
* [x] Host and deploy Blazor
  - [x] Link *Servers*, *Hosting*, and *Host and deploy* topics in ASP.NET Core docs to cover server-side deployment
  - [x] Standalone deployments
  - [x] Hosting in ASP.NET Core
  - [x] Deployment
  - [x] IL trimming
  - [ ] Azure App Service hosting
  - [ ] Azure Storage/CDN hosting
  * [ ] Blazor directory structure (https://github.com/aspnet/Blazor/issues/413)
  * [ ] Deployment of Blazor to non-WebAssembly browsers (asm.js)
* [ ] Error handling (requires further deliberation)
* [ ] Troubleshoot Blazor
  * [ ] Blazor common errors reference

# Notes

* Blazor topics titles will contain "Blazor" as the technology name (and not "ASP.NET Core"). Where possible, the name will be prefixed to the content name (e.g., "Blazor components", "Blazor Security," "Blazor Routing"). In some cases, "Blazor" works better inline (e.g, "Build a Blazor app with Visual Studio"). Links within topics won't include "Blazor" (e.g., "To learn more, see the \[Components](xref:xxxx) topic.").
* No doc stubs
* "*Blazor is preview*" INCLUDE notice on every topic
* No work-in-progress or upcoming features lists
* Release notes to be maintained in the Blazor repo
