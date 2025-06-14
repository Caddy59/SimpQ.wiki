# Installation

## 1. Add the NuGet Package

Install **SimpQ** using the .NET CLI:

```bash
dotnet add package SimpQ.SqlServer
```

Or via the NuGet Package Manager in Visual Studio:

1.  **Right-click your project** → **Manage NuGet Packages**.  
2.  **Search for** `SimpQ.SqlServer`.  
3.  Click **Install**.

> SimpQ targets **.NET 9**.

## 2. Register Services

In your `Program.cs`, configure **SimpQ** by registering its services in the dependency injection container.

Use the following to register the SQL Server implementation and provide the connection string:

```csharp
builder.Services.AddSimpQSqlServer(connectionString);
```

Next, register the `SimpQFilterJsonConverter` to enable deserialization of incoming filter requests via JSON. Add it to your JSON options configuration:

```csharp
builder.Services.AddControllers().AddJsonOptions(opt => {
    opt.JsonSerializerOptions.Converters.Add(new SimpQFilterJsonConverter());
});
```

Optionally, you can customize SimpQ's behavior — such as the maximum filter nesting level — by configuring the `SimpQOptions` class using either configuration binding or direct code-based setup:

```csharp
builder.Services.Configure<SimpQOptions>(
    builder.Configuration.GetSection("SimpQ"));
```

> The default value of `MaxFilterNestingLevel` is **2**. You can increase this limit if your application needs to support more deeply nested filter conditions.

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