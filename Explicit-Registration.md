While ConventionalOptions is most convenient when the auto-registration API is used, there may be times when you need to register discrete option types.  In these cases, the ```RegisterOptions<TOptions>(IConfiguration)``` extension method can be used.

### Example Usage

```C#
var configuration = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string>
    {
        {"Test:StringProperty", "TestValue"},
        {"Test:IntProperty", "2"}
    }).Build();

var services = new ServiceCollection();
services.AddOptions();
services.RegisterOptions<TestOptions>(configuration);
_container = services.BuildServiceProvider();


// resolve TestOptions
var actualOptions = _container.GetService<TestOptions>();