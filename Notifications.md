<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>


# 📣 Notifications

NexMediator supports **publish-subscribe** style notifications using the `INexNotification` interface.

This is useful for sending **fire-and-forget events** that are handled by one or more handlers — usually to trigger side effects.



## 🔄 What is a Notification?

A notification is:

- Fire-and-forget (no return type)
- Handled by one or more `INexNotificationHandler<T>`
- Executed in **parallel by default**



## ✅ Publishing Notifications

To publish a notification, call:

```csharp
await nexMediator.Publish(new AuctionCreatedNotification(auction.Id));
```

All registered handlers for that notification type will be resolved and executed.



## 📦 Example 1: AuctionCreatedNotification

Used to invalidate cache after a new auction is created.

```csharp
public record AuctionCreatedNotification(Guid AuctionId) : INexNotification;
```

### Handler:

```csharp
public class AuctionCreatedCacheInvalidationHandler : INexNotificationHandler<AuctionCreatedNotification>
{
    public Task Handle(AuctionCreatedNotification notification, CancellationToken ct)
        => _cache.RemoveByPrefixAsync("Auctions:", ct);
}
```



## 📦 Example 2: BidPlacedNotification

Simulates an email being sent when a bid is placed.

```csharp
public record BidPlacedNotification(Guid AuctionId, Guid BidderId, decimal Amount, DateTime PlacedAt) : INexNotification;
```

### Handler:

```csharp
public class EmailNotificationHandler : INexNotificationHandler<BidPlacedNotification>
{
    public Task Handle(BidPlacedNotification notification, CancellationToken ct)
    {
        Console.WriteLine($"[Email] Bidder {notification.BidderId} placed {notification.Amount:C} on auction {notification.AuctionId}");
        return Task.CompletedTask;
    }
}
```

> ⚠️ All notification handlers are executed in **parallel by default**.



## 🔂 Advanced: Sequential Notification Dispatch (FIFO)

If you want to guarantee execution order, you can implement a custom dispatcher.

### Step 1 — Wrap your events

```csharp
public record DomainEventsWrapper(IReadOnlyCollection<INexNotification> Notifications) : INexNotification;
```

### Step 2 — Dispatcher

```csharp
public class NotificationDispatcher : INexNotificationHandler<DomainEventsWrapper>
{
    private readonly IServiceProvider _provider;

    public NotificationDispatcher(IServiceProvider provider)
    {
        _provider = provider;
    }

    public async Task Handle(DomainEventsWrapper wrapper, CancellationToken ct)
    {
        foreach (var domainEvent in wrapper.Notifications)
        {
            var handlers = _provider.GetServices(typeof(INexNotificationHandler<>).MakeGenericType(domainEvent.GetType()));

            foreach (var handler in handlers)
            {
                var method = handler.GetType().GetMethod("Handle");
                if (method != null)
                    await (Task)method.Invoke(handler, new object[] { domainEvent, ct })!;
            }
        }
    }
}
```

### Step 3 — Publish it

```csharp
await nexMediator.Publish(new DomainEventsWrapper(myEvents));
```



## 🧪 Bonus: No special registration needed

You do **not** need to register handlers manually or scan assemblies if they are in the same project.

If you're using `AddNexMediator(...)` and your handler is defined like this:

```csharp
public class EmailNotificationHandler : INexNotificationHandler<BidPlacedNotification> { ... }
```

NexMediator will find and invoke it automatically.



Notifications are powerful for triggering side effects and decoupling responsibilities from request handlers.

Next → [Streaming](Streaming.md)
