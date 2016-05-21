Using the `AddRush` extension method in the core package, you can add the required service to your `IServiceCollection`:

```c#
var services = new ServiceCollection();

services.AddRush();
```

Optionally, add channels into the service collection by calling their extension methods:
```c#
var services = new ServiceCollection();

services.AddRush();
services.AddRushInMemory();
```

After building an `IServiceProvider` you will be able to resolve both an `ISendingStream<T>` for sending, and an `IReceivingStream<T>` for receiving.

```c#
var services = new ServiceCollection();

services.AddRush();
services.AddRushInMemory();

var serviceProvider = services.BuildServiceProvider();

var sender = serviceProvider.GetRequiredService<ISendingStream<string>>();
```

Sending is asynchronous and will return a `Task`:

```c#
var services = new ServiceCollection();

services.AddRush();
services.AddRushInMemory();

var serviceProvider = services.BuildServiceProvider();

var sender = serviceProvider.GetRequiredService<ISendingStream<string>>();

await sender.SendAsync("Hello, World!");
```

That's it. You're up and running!