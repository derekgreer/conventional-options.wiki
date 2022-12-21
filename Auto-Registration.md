ConventionalOptions provides the ```RegisterOptionsFromAssemblies(params Assembly[] assemblies)``` extension method for auto-registering all types with a suffix of **Options**.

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
services.RegisterOptionsFromAssemblies(Assembly.GetExecutingAssembly());
_container = services.BuildServiceProvider();


// resolve TestOptions
var actualOptions = _container.GetService<TestOptions>();