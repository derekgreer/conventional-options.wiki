While ConventionalOptions is most convenient when the auto-registration API is used, there may be times when you need to register discrete option types.  In these cases, the ```RegisterOptions<TOptions>()``` extension method can be used.  

_(Note: The configuration instance is explicitly registered for this example, but will generally be registered for you if using IHostBuilder.)_

### Example Usage

```C#
var configuration = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string>
    {
        {"Test:StringProperty", "TestValue"},
        {"Test:IntProperty", "2"}
    }).Build();

var services = new ServiceCollection();
services.AddSingleton<IConfiguration>(configuration);
services.AddOptions();
services.RegisterOptions<TestOptions>();
_container = services.BuildServiceProvider();


// resolve TestOptions
var actualOptions = _container.GetService<TestOptions>();