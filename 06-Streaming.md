<p align="left">
  <img src="assets/logo-nexmediator.png" alt="NexMediator Logo" width="100"/>
</p>


# 📡 Streaming with INexStreamRequest

NexMediator supports streaming responses using `IAsyncEnumerable<T>` through the interface `INexStreamRequest<T>`.

This is useful for:

- Long-running queries
- Server push scenarios
- UI updates that consume live streams


## 🧩 What is INexStreamRequest?

It works like a query, but instead of returning a single result, it returns a stream of values asynchronously.


## 📦 Example: StreamAuctionsEndingSoon

This example streams auctions that will end in the next 48 hours, ordered by `EndDate`.

```csharp
public record StreamAuctionsEndingSoon() : INexStreamRequest<AuctionSummaryDto>;
```

```csharp
public class StreamAuctionsEndingSoonHandler : INexStreamRequestHandler<StreamAuctionsEndingSoon, AuctionSummaryDto>
{
    private readonly IAuctionRepository _repository;

    public StreamAuctionsEndingSoonHandler(IAuctionRepository repository)
    {
        _repository = repository;
    }

    public async IAsyncEnumerable<AuctionSummaryDto> Handle(StreamAuctionsEndingSoon request, [EnumeratorCancellation] CancellationToken ct)
    {
        var now = DateTime.UtcNow;
        var auctions = await _repository.GetEndingSoonAsync(now.AddHours(48), ct);

        foreach (var auction in auctions.OrderBy(a => a.EndDate))
        {
            yield return new AuctionSummaryDto(auction.Id, auction.BoardGame.Title, auction.EndDate);
            await Task.Delay(50, ct); // simulate streaming delay
        }
    }
}
```


## 🧪 DTO used

```csharp
public record AuctionSummaryDto(Guid Id, string Title, DateTime EndDate);
```


## 🧬 Sample usage in controller

```csharp
await foreach (var auction in nexMediator.Stream(new StreamAuctionsEndingSoon(), ct))
{
    Console.WriteLine($"Auction: {auction.Title} | Ends at: {auction.EndDate}");
}
```


## 🧠 Notes

- Stream requests are great for UI polling, dashboards, or log exports
- They are supported natively by NexMediator and do not need special configuration
- Behaviors like validation or logging still work on streamed handlers


Streaming opens the door for responsive and reactive data flows in your CQRS architecture.

Next step → [ASP.NET Core Integration](07-ASPNetCore-Integration)
