<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>

# 🚀 Getting Started

Welcome to **NexMediator**, is a clean, modular, and testable mediator engine for .NET 8+ applications. It provides:

- ✅ Request / Command / Query handling with pipeline support
- 📣 Parallel notification publishing
- 📡 Async streaming with `IAsyncEnumerable<T>`
- 🧱 Built-in behaviors for validation, logging, caching, and transactions
- ⚡ Delegate caching via compiled expressions (no reflection)
- 🔐 Full DI and scoped lifetime support
- 🧪 Designed for unit testing and modular architecture (Clean Architecture / DDD)

## 💡 Why the name “NexMediator”?

**NexMediator** is short, modern, and meaningful:

- **Nex**:
  - **Next** → Represents evolution and improvement over existing tools like MediatR
  - **Nexus** → A central coordination point, just like a mediator
  - **Nex** → Clean, minimal and memorable

- **Mediator**:
  - Recognizable by .NET developers
  - Communicates its role in CQRS and orchestration

**Together: NexMediator** = A clean, testable, high-performance orchestration layer for modern .NET apps.


## 📦 What is NexMediator?

This is a **meta NuGet package** — it references and orchestrates the following real components:

- `NexMediator` – *(project metadata for NuGet)*
- `NexMediator.Core` – execution engine, pipeline, stream support
- `NexMediator.Abstractions` – contracts like `INexRequest`, `INexCommand`, `INexQuery`, etc.
- `NexMediator.Pipeline.Behaviors` – logging, validation, caching, transaction
- `NexMediator.Extensions` – registration via `AddNexMediator(...)`

> 🧠 All you need to reference in your application is `NexMediator`.



## 📥 Installation

Install the main package via CLI:

```bash
dotnet add package NexMediator
```

Or via NuGet Package Manager:

```powershell
Install-Package NexMediator
```

## 🛠️ Service Registration

You can register NexMediator in your `Program.cs` using one of the following patterns:


### ✅ Minimal setup (no behaviors)

```csharp
builder.Services.AddNexMediator();
```

Registers only the core engine and handlers.



### ✅ Add selected behaviors

```csharp
builder.Services.AddNexMediator(options =>
{
    options.AddBehavior(typeof(LoggingBehavior<,>), 1);
    options.AddBehavior(typeof(FluentValidationBehavior<,>), 2);
});
```



### ✅ Register all built-in behaviors

```csharp
builder.Services.AddNexMediator(options =>
{
    options.AddBehavior(typeof(LoggingBehavior<,>), 1);
    options.AddBehavior(typeof(FluentValidationBehavior<,>), 2);
    options.AddBehavior(typeof(CachingBehavior<,>), 3);
    options.AddBehavior(typeof(TransactionBehavior<,>), 4);
});
```



### ✅ Register all built-in behaviors and CustomBehavior

```csharp
builder.Services.AddNexMediator(options =>
{
    options.AddBehavior(typeof(LoggingBehavior<,>), 1);
    options.AddBehavior(typeof(FluentValidationBehavior<,>), 2);
    options.AddBehavior(typeof(CachingBehavior<,>), 3);
    options.AddBehavior(typeof(TransactionBehavior<,>), 4);
    options.AddBehavior(typeof(CustomBehavior<,>), 99); // your custom behavior
});
```



> 📌 Behaviors are executed in the order you define via the second argument (e.g. `order: 1`, `order: 2`, etc).



## 🧩 Default Behavior Execution Order

| Order | Behavior                    |
|-------|-----------------------------|
| 1     | `LoggingBehavior<,>`        |
| 2     | `FluentValidationBehavior<,>` |
| 3     | `CachingBehavior<,>`        |
| 4     | `TransactionBehavior<,>`    |
| 5     | `CustomBehavior<,>`  (optional)  |

---

✅ NexMediator will auto-discover:

- `INexRequestHandler<T,R>`
- `INexNotificationHandler<T>`
- `INexStreamRequestHandler<TRequest, TItem>`
- `IValidator<T>` from FluentValidation (if present)



Next step → [Core Concepts](02-Core-Concepts)
