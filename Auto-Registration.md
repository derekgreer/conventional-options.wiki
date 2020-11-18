ConventionalOptions provides the ```RegisterOptionsFromAssemblies(IConfiguration config, params Assembly[] assemblies)``` extension method for auto-registering all types with a suffix of **Options**.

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
services.RegisterOptionsFromAssemblies(configuration, Assembly.GetExecutingAssembly());
_container = services.BuildServiceProvider();


// resolve TestOptions
var actualOptions = _container.GetService<TestOptions>();