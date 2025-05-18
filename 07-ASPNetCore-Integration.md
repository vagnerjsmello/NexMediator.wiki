<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>

# 🔧 ASP.NET Core Integration

NexMediator integrates seamlessly into ASP.NET Core applications using standard `IServiceCollection` and `INexMediator` injection.

It works perfectly with:

- Minimal API
- MVC Controllers
- Worker Services
- Console Apps
- gRPC or any .NET DI-based project


## ✅ Quick Start

For a minimal setup, all you need is:

```csharp
builder.Services.AddNexMediator();
```

This registers the mediator engine and scans for request and notification handlers.

> 📘 Want to enable validation, logging, caching or transactions?  
> See: [Behaviors and Pipeline](Behaviors-and-Pipeline.md) and [Examples](Examples.md)


## 🧩 Full Setup Example

If you want the full production-ready setup:

```csharp
builder.Services.AddMemoryCache();
builder.Services.AddScoped<ICache, MemoryRequestCache>();
builder.Services.AddScoped<ITransactionManager, EfCoreTransactionManager>();
builder.Services.AddScoped<ICorrelationContext, CorrelationContext>();

builder.Services.AddNexMediator(options =>
{
    options.AddBehavior(typeof(LoggingBehavior<,>), 1);
    options.AddBehavior(typeof(FluentValidationBehavior<,>), 2);
    options.AddBehavior(typeof(CachingBehavior<,>), 3);
    options.AddBehavior(typeof(TransactionBehavior<,>), 4);
});
```


## 🧩 Middleware Setup

To enable `X-Correlation-ID` tracking and global error handling:

```csharp
app.UseMiddleware<CorrelationMiddleware>();
app.UseGlobalExceptionHandling();
```

These are optional but recommended for observability and developer experience.


## 📍 Minimal API + NexMediator

You can inject `INexMediator` directly into your route handlers:

```csharp
group.MapPost("/", async ([FromBody] CreateAuctionCommand command, INexMediator nexMediator) =>
{
    var result = await nexMediator.Send(command);
    return result;
});
```

Works with:

- Send (commands & queries)
- Publish (notifications)
- Stream (IAsyncEnumerable<T>)


## 🧪 Console App or Worker Example

NexMediator works outside ASP.NET too:

```csharp
var services = new ServiceCollection();
services.AddNexMediator();
var provider = services.BuildServiceProvider();

var nexMediator = provider.GetRequiredService<INexMediator>();
var result = await nexMediator.Send(new CreateAuctionCommand(...));
```


## 💡 Final Notes

- You can use `INexMediator` anywhere via constructor injection
- Works in hosted services, background jobs, tests, or microservices
- Behaviors and pipeline run exactly the same in all environments

Next step → [Contributing](Contributing.md)
