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

# Methods and Overloads

## `ExecuteQueryAsync<TEntity>(string rawQuery, QueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)`

Executes a non-paginated query against the provided `rawQuery`, applying filtering, ordering, and selection as specified in the `queryParams`.

Use this method when you want to retrieve all matching records without pagination.

```csharp
Task<QueryResult<TEntity>> ExecuteQueryAsync<TEntity>(string rawQuery, QueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)
```

**Parameters**

- `rawQuery`: A SQL `SELECT` query string to be executed.
- `queryParams`: A `QueryParams` object containing filters, ordering, and selected fields.
- `timeout`: Optional command timeout in milliseconds. Default is `30000` (30 seconds).
- `cancellationToken`: Optional `CancellationToken` to cancel the operation.

## `ExecuteQueryAsync<TEntity>(string rawQuery, string rawInitSql, QueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)`

Executes a non-paginated query and allows executing a preparatory SQL statement before the main query via the `rawInitSql` parameter.

Use `rawInitSql` to define a Common Table Expression (CTE), create temporary tables, or prepare intermediate results before executing the main `rawQuery`.

## `ExecuteOffsetPagedQueryAsync<TEntity>(string rawQuery, OffsetPagedQueryParams queryParams, int limit = 10000, int timeout = 30000, CancellationToken cancellationToken = default)`

Executes an offset-based paginated query using the provided `rawQuery` and applies filtering, ordering, and pagination parameters from `queryParams`.

Use this method for classic page-based navigation (e.g., page 1, page 2, etc.), where `Page` and `PageSize` define the current view.

```csharp
Task<OffsetPagedQueryResult<TEntity>> ExecuteOffsetPagedQueryAsync<TEntity>(string rawQuery, OffsetPagedQueryParams queryParams, int limit = 10000, int timeout = 30000, CancellationToken cancellationToken = default)
```

**Parameters**

- `rawQuery`: A SQL `SELECT` query string to be executed.
- `queryParams`: A `OffsetPagedQueryParams` object containing filters, ordering, and selected fields.
- `limit`: Optional maximum number of rows per query Default is `10000`.
- `timeout`: Optional command timeout in milliseconds. Default is `30000` (30 seconds).
- `cancellationToken`: Optional `CancellationToken` to cancel the operation.

## `ExecuteOffsetPagedQueryAsync<TEntity>(string rawQuery, string rawInitSql, OffsetPagedQueryParams queryParams, int limit = 10000, int timeout = 30000, CancellationToken cancellationToken = default)`

Performs an offset-based paginated query and allows executing a preparatory SQL statement before the main query via the `rawInitSql` parameter.

Use `rawInitSql` to define a Common Table Expression (CTE), create temporary tables, or prepare intermediate results before executing the main `rawQuery`.

## `ExecuteKeysetPagedQueryAsync<TEntity>(string rawQuery, KeysetPagedQueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)`

Executes a keyset-based paginated query using the provided `rawQuery`, returning a slice of results based on cursor-like key values from `queryParams`.

Use this method when you need efficient pagination over large or changing datasets using stable key fields (e.g., `Id`, `CreatedAt`).

```csharp
Task<KeysetPagedQueryResult<TEntity>> ExecuteKeysetPagedQueryAsync<TEntity>(string rawQuery, KeysetPagedQueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)
```

**Parameters**

- `rawQuery`: A SQL `SELECT` query string to be executed.
- `queryParams`: A `KeysetPagedQueryParams` object containing filters, ordering, and selected fields.
- `timeout`: Optional command timeout in milliseconds. Default is `30000` (30 seconds).
- `cancellationToken`: Optional `CancellationToken` to cancel the operation.

## `ExecuteKeysetPagedQueryAsync<TEntity>(string rawQuery, string rawInitSql, KeysetPagedQueryParams queryParams, int timeout = 30000, CancellationToken cancellationToken = default)`

Performs a keyset-based paginated query and allows executing a preparatory SQL statement before the main query via the `rawInitSql` parameter.

Use `rawInitSql` to define a Common Table Expression (CTE), create temporary tables, or prepare intermediate results before executing the main `rawQuery`.

# Request Models

SimpQ query methods accept structured request models that allow you to dynamically define filters, ordering, selected fields, and pagination. These models can be composed from the client (e.g., a frontend app) and serialized as JSON in an HTTP request.

## `QueryParams`

Base model used across all request types.

```csharp
public record QueryParams {
    public List<Select>? Select { get; set; }
    public FilterGroup? Filters { get; set; }
    public List<Order>? Order { get; set; }
}
```

| Property  | Type              | Description                                                                 |
|-----------|-------------------|-----------------------------------------------------------------------------|
| `Select`  | `List<Select>?`   | Optional. Specifies which fields to include in the SQL `SELECT` clause.     |
| `Filters` | `FilterGroup?`    | Optional. Logical grouping of one or more filters. Supports nesting.        |
| `Order`   | `List<Order>?`    | Optional. One or more field-level ordering instructions.                    |

## `OffsetPagedQueryParams`

Used for offset-based pagination, inherits from QueryParams.

```csharp
public sealed record OffsetPagedQueryParams : QueryParams {
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 25;
}
```

| Property   | Type   | Description                                      |
|------------|--------|--------------------------------------------------|
| `Page`     | `int`  | 1-based index of the page to retrieve.           |
| `PageSize` | `int`  | Number of results to return per page. Default is 25. |


## `KeysetPagedQueryParams`

Used for keyset pagination, inherits from QueryParams.

```csharp
public sealed record KeysetPagedQueryParams : QueryParams {
    public int PageSize { get; set; } = 25;
    public IReadOnlyDictionary<string, object>? Next { get; set; }
    public bool IsDescending { get; set; } = true;
}
```

| Property       | Type                                 | Description                                                              |
|----------------|--------------------------------------|--------------------------------------------------------------------------|
| `PageSize`     | `int`                                | Number of results per page.                                              |
| `Next`         | `IReadOnlyDictionary<string, object>`| The key values from the last row of the previous page.                   |
| `IsDescending` | `bool`                               | Whether results should be sorted in descending order. Default is `true`. |

## `Select`

Represents a single field to be included in the query's projection.

```csharp
public record Select {
    public string Field { get; set; } = default!;
}
```

| Property | Type     | Description                                              |
|----------|----------|----------------------------------------------------------|
| `Field`  | `string` | Name of the field to include in the SQL `SELECT` clause. |


## `FilterCondition` (implements `IFilter`)

Represents a simple field-level filter.

```csharp
public record FilterCondition : IFilter {
    public string Field { get; set; } = default!;
    public string Operator { get; set; } = default!;
    public object Value { get; set; } = default!;
}
```

| Property   | Type     | Description                                               |
|------------|----------|-----------------------------------------------------------|
| `Field`    | `string` | Name of the field to filter on.                           |
| `Operator` | `string` | The operator to use (e.g., `"equals"`, `"less"`, `"in"`). |
| `Value`    | `object` | The value to compare against.                             |

## `FilterGroup` (implements `IFilter`)

Allows grouping of filters using logical operators.

```csharp
public record FilterGroup : IFilter {
    public string Logic { get; set; } = "and";
    public IReadOnlyCollection<IFilter> Conditions { get; set; } = [];
}
```

| Property     | Type                         | Description                                                              |
|--------------|------------------------------|--------------------------------------------------------------------------|
| `Logic`      | `string`                     | `"and"` or `"or"` — how to combine the filters.                         |
| `Conditions` | `IReadOnlyCollection<IFilter>` | A list of filters (`FilterCondition` or nested `FilterGroup` instances). |

## `Order`

Represents an ordering instruction for a single field.

```csharp
public record Order {
    public string Field { get; set; } = default!;
    public string Direction { get; set; } = "asc";
}
```

| Property   | Type     | Description                               |
|------------|----------|-------------------------------------------|
| `Field`    | `string` | Name of the field to sort by.             |
| `Direction`| `string` | `"asc"` or `"desc"`. Default is `"asc"`.  |

# Response Models

SimpQ defines standardized result wrappers for both paged and unpaged queries.

## `QueryResult<TEntity>`

Base type for all results.

```csharp
public record QueryResult<TEntity> where TEntity : IReportEntity, new() {
    public IReadOnlyCollection<TEntity> Data { get; init; }
}
```

| Property | Type                          | Description                            |
|----------|-------------------------------|----------------------------------------|
| `Data`   | `IReadOnlyCollection<TEntity>`| Collection of entities from the query. |

## `OffsetPagedQueryResult<TEntity>`

Used when executing offset-based queries.

```csharp
public record OffsetPagedQueryResult<TEntity> : QueryResult<TEntity> {
    public int CurrentPage { get; init; }
    public int PageSize { get; init; }
    public int PageCount { get; init; }
    public int RowCount { get; init; }
}
```

| Property      | Type   | Description                                                               |
|---------------|--------|---------------------------------------------------------------------------|
| `CurrentPage` | `int`  | Current page number (1-based).                                            |
| `PageSize`    | `int`  | Number of records returned per page.                                     |
| `PageCount`   | `int`  | Total number of pages (calculated from `RowCount` and page size).        |
| `RowCount`    | `int`  | Total number of records matching the query (before paging).              |

## `KeysetPagedQueryResult<TEntity>`

Used when executing keyset-based queries.

```csharp
public record KeysetPagedQueryResult<TEntity> : QueryResult<TEntity> {
    public int PageSize { get; init; }
    public bool HasMore { get; init; }
    public IReadOnlyDictionary<string, object?>? Next { get; init; }
    public bool IsDescending { get; init; }
}
```

| Property       | Type                                    | Description                                                                 |
|----------------|-----------------------------------------|-----------------------------------------------------------------------------|
| `PageSize`     | `int`                                   | Number of records returned.                                                 |
| `HasMore`      | `bool`                                  | Indicates if there are more results after this page.                        |
| `Next`         | `IReadOnlyDictionary<string, object?>?` | Key values of the last row — to be passed back as the `Next` input for the next query. |
| `IsDescending` | `bool`                                  | Whether results were sorted in descending order.                            |
