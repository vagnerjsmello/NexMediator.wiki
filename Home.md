<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>


# Wiki

Welcome to the **NexMediator** documentation — a modern, extensible, and high-performance .NET library that implements the Mediator pattern with full CQRS support.

This wiki is based on the real `AuctionBoardGame` implementation, showcasing production-ready examples using `INexCommand`, `INexQuery`, notifications, caching, validation, streaming and more.

---

## ✨ What is NexMediator?

**NexMediator** is a clean, modular, and testable mediator engine for .NET 6+ applications. It provides:

- ✅ Request / Command / Query handling with pipeline support
- 📣 Parallel notification publishing
- 📡 Async streaming with `IAsyncEnumerable<T>`
- 🧱 Built-in behaviors for validation, logging, caching, and transactions
- ⚡ Delegate caching via compiled expressions (no reflection)
- 🔐 Full DI and scoped lifetime support
- 🧪 Designed for unit testing and modular architecture (Clean Architecture / DDD)

---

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

---

## 📚 Wiki Sections

- [Getting Started](Getting-Started.md)
- [Core Concepts](Core-Concepts.md)
- [Command & Query Examples](Examples.md)
- [Behaviors and Middleware](Behaviors-and-Pipeline.md)
- [Notifications](Notifications.md)
- [Streaming](Streaming.md)
- [ASP.NET Core Integration](ASPNetCore-Integration.md)
- [Contributing](Contributing.md)

