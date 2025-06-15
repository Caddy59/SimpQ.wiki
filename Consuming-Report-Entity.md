Once you've created a model that implements `IReportEntity`, you can use it to execute dynamic queries via the `IReportQueryRaw` service. This interface allows you to filter, sort, and paginate results from raw SQL queries.

# Dependency Injection

Inject `IReportQueryRaw` into your controller or service:

```csharp
[ApiController]
[Route("[controller]")]
public class InvoiceController(IReportQueryRaw reportQueryRaw) : ControllerBase
```

# Offset-based Pagination

Use ExecuteOffsetPagedQueryAsync<TEntity>() when paginating by page number and size.

```csharp
[HttpPost("GetOffset")]
public async Task<OffsetPagedQueryResult<Invoice>> GetOffset(OffsetPagedQueryParams request, CancellationToken cancellationToken = default) {
    var rawQuery = """
        SELECT
            id.Id AS [TransactionId],
            ih.[Date],
            ih.CashierName,
            id.ProductName,
            id.Price
        FROM InvoiceHeader ih
        INNER JOIN InvoiceDetail id ON ih.Id = id.InvoiceHeaderId
    """;

    return await reportQueryRaw.ExecuteOffsetPagedQueryAsync<Invoice>(rawQuery, request, cancellationToken: cancellationToken);
}
```

# Keyset-based Pagination

Use ExecuteKeysetPagedQueryAsync<TEntity>() to paginate by position using stable key values (like CreatedAt or Id).

```csharp
[HttpPost("GetKeyset")]
public async Task<KeysetPagedQueryResult<Invoice>> GetKeyset(KeysetPagedQueryParams request, CancellationToken cancellationToken = default) {
    var rawQuery = """
        SELECT
            id.Id AS [TransactionId],
            ih.[Date],
            ih.CashierName,
            id.ProductName,
            id.Price
        FROM InvoiceHeader ih
        INNER JOIN InvoiceDetail id ON ih.Id = id.InvoiceHeaderId
    """;

    return await reportQueryRaw.ExecuteKeysetPagedQueryAsync<Invoice>(rawQuery, request, cancellationToken: cancellationToken);
}
```