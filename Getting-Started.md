# Installation

## Add the NuGet Package

Install **SimpQ** using the .NET CLI:

```bash
dotnet add package SimpQ.SqlServer
```

Or via the NuGet Package Manager in Visual Studio:

1.  **Right-click your project** → **Manage NuGet Packages**.  
2.  **Search for** `SimpQ.SqlServer`.  
3.  Click **Install**.

> ✅ SimpQ supports **.NET 8**, **.NET 9** and **.NET 10**.

## Register Services

To get started with SimpQ in your application, register its services in the dependency injection container inside `Program.cs`.

### Register the SQL Server Implementation

Use the following to register the SQL Server implementation and provide the connection string:

```csharp
builder.Services.AddSimpQSqlServer(connectionString);
```

### Enable Filter Deserialization

To allow SimpQ to parse incoming filters from JSON (e.g., `FilterGroup` and `FilterCondition`), you must register the `SimpQFilterJsonConverter` in your `JsonOptions` configuration:

```csharp
builder.Services.AddControllers().AddJsonOptions(opt => {
    opt.JsonSerializerOptions.Converters.Add(new SimpQFilterJsonConverter());
});
```

This enables nested logical conditions (`and`, `or`) and flexible comparisons (`equals`, `less`, `in`, etc.) to be parsed from HTTP requests.

### Optional: Customize SimpQ with `SimpQOptions`

You can customize SimpQ behavior by configuring the `SimpQOptions` class. This can be done via configuration binding:

```csharp
builder.Services.Configure<SimpQOptions>(
    builder.Configuration.GetSection("SimpQ"));
```

Or directly in code:

```csharp
builder.Services.Configure<SimpQOptions>(options => {
    options.MaxFilterNestingLevel = 3;
});
```

#### SimpQOptions

The `SimpQOptions` class allows you to customize global behavior of SimpQ at runtime.

```csharp
public sealed class SimpQOptions {
    public byte MaxFilterNestingLevel { get; set; } = 2;
}
```

> ℹ️ `MaxFilterNestingLevel` defines how deep nested `FilterGroup` logic (e.g., `and`, `or`) is allowed.  
> The default is **2**, which supports moderate complexity. You may increase or reduce this limit as needed.

# Usage

Create your model class that represents the columns of the query, and implement the `IReportEntity` interface.

Use attributes to:

- Declare SQL column types and names using `[Column]`
- Enable filtering and sorting using `[AllowedToFilter]` and `[AllowedToOrder]`
- Configure offset-based pagination using `[DefaultOrder]` to specify a default sort order
- Configure keyset-based pagination using `[KeysetPaginationKey]` to specify keyset pagination keys

Here’s a full example:

```csharp
public class Invoice : IReportEntity {
    [Column((int)SqlDbType.Int, name: "TransactionId")]
    [KeysetPaginationKey]
    [DefaultOrder]
    [AllowedToFilter]
    [AllowedToOrder]
    public int Id { get; set; }

    [Column((int)SqlDbType.DateTime)]
    [AllowedToFilter]
    public DateTime Date { get; set; }

    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    public string CashierName { get; set; } = default!;

    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    [AllowedToOrder]
    public string ProductName { get; set; } = default!;

    [Column((int)SqlDbType.Decimal)]
    [AllowedToOrder]
    public decimal Price { get; set; }
}
```

> You can use both types of pagination in the same model.

To execute queries with SimpQ, inject the `IReportQueryRaw` service into your controller (or class). Depending on your use case, you can choose between **offset-based** or **keyset-based** pagination. Regardless of the pagination strategy, you must define a base query that SimpQ will use to dynamically apply filtering, sorting, and pagination rules.

Below is an example `InvoiceController` that handles both types:

```csharp
public class InvoiceController(IReportQueryRaw reportQueryRaw) : ControllerBase {
    [HttpPost("GetOffset")]
    public async Task<OffsetPagedQueryResult<Invoice>> GetOffset(OffsetPagedQueryParams request, CancellationToken cancellationToken) {
        var rawQuery = """
            SELECT
                id.Id [TransactionId],
                ih.[Date],
                ih.CashierName,
                id.ProductName,
                id.Price
            FROM InvoiceHeader ih
            INNER JOIN InvoiceDetail id ON ih.Id = id.InvoiceHeaderId
        """;

        return await reportQueryRaw.ExecuteOffsetPagedQueryAsync<Invoice>(rawQuery, request, cancellationToken: cancellationToken);
    }

    [HttpPost("GetKeyset")]
    public async Task<KeysetPagedQueryResult<Invoice>> GetKeyset(KeysetPagedQueryParams request, CancellationToken cancellationToken) {
        var rawQuery = """
            SELECT
                id.Id [TransactionId],
                ih.[Date],
                ih.CashierName,
                id.ProductName,
                id.Price
            FROM InvoiceHeader ih
            INNER JOIN InvoiceDetail id ON ih.Id = id.InvoiceHeaderId
        """;

        return await reportQueryRaw.ExecuteKeysetPagedQueryAsync<Invoice>(rawQuery, request, cancellationToken: cancellationToken);
    }
}
```

> You must ensure the SQL columns names and types match the model's `[Column]` attributes — otherwise, the mapping will fail at runtime.