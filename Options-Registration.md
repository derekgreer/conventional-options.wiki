When authoring an ASP.Net Core MVC application, developers use an ```AddOptions()``` extension method on the ```IServiceCollection``` type which registers a suite of types used by the Options API.  ConventionalOptions expects this extension method will be used for ASP.NET MVC applications.  There may be occasions when developers wish to use the Options API outside of the context of ASP.Net Core MVC with an alternate DI Container.  For these cases, An ```AddOptions()``` extension method is provided for each of the supported containers within the corresponding NuGet package.

For example, when working with Autofac, one would use the ```AddOptions()``` method provided by the ConventionalOptions.Autofac package in addition to the ConventionalOptions registration extension methods:

```csharp
var container = new ContainerBuilder()
                    .AddOptions()                                   // register Microsoft.Extensions.Options types
                    .RegisterOptions<TestOptions>()                 // ConventionalOptions registration
                    .Build();
```