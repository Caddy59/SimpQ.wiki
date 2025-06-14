# Implement `IReportEntity`

To configure a model class as a report entity, start by implementing the `IReportEntity` interface. This is a marker interface — it doesn’t require any methods or properties to be implemented.

# Attributes

Once your class implements `IReportEntity`, decorate its properties using the attributes below to control how SimpQ will generate queries for filtering, sorting, and pagination.

| Attribute | Description | Notes |
|----------|-------------|-------|
| `Column(int dbType, string? name = null)` | Maps the property to a specific SQL column and its type. | `dbType` should be the integer value of a database type enum (e.g., SQL Server `SqlDbType.Int` → `8`). While SimpQ is agnostic to the enum source, consistency is expected across the project.<br>`name` is optional and represents the column name in the SQL query — it defaults to the property name if not provided. |
| `DefaultOrder(int priority = 0, OrderDirection direction = Ascending)` | Defines the default sort order if none is provided in the query. | Required when using offset pagination.<br>You can declare multiple default order columns, but be sure to set the `priority` to control the evaluation order. |
| `KeysetPaginationKey(int priority = 0)` | Declares the property as a keyset pagination key field. | Required when using keyset pagination.<br>You can declare multiple keyset keys, and `priority` determines their sorting precedence. |
| `AllowedToFilter` | Marks the property as filterable in queries. | Used for `filter.field` in incoming JSON. |
| `AllowedToOrder` | Marks the property as sortable in queries. | Used for `order.field` in incoming JSON. |

> ⚠️ **Important:** SQL column names and data types must match the `[Column]` attributes. Mismatches will cause runtime mapping errors.

> 🧩 You can configure a single model to support both offset-based and keyset-based pagination by applying both `[DefaultOrder]` and `[KeysetPaginationKey]` attributes to appropriate properties.

# Offset-based pagination example

This example demonstrates how to configure a report entity for offset-based pagination. It uses `[DefaultOrder]` to specify the fallback ordering when no order is provided in the request.

```csharp
public class Customer : IReportEntity {
    // Maps to the "Id" column in SQL. Not filterable or sortable.
    [Column((int)SqlDbType.Int)]
    public int Id { get; set; }
    
    // Maps to the "FullName" column in SQL.
    // Allows filtering and ordering by "Name" in the query.
    [Column((int)SqlDbType.VarChar, name: "FullName")]
    [AllowedToFilter]
    [AllowedToOrder]
    public string Name { get; set; }

    // Filterable column, maps directly to "Address".
    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    public string Address { get; set; }

    // Filterable column, maps directly to "Email".
    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    public string Email { get; set; }

    // Allows both filtering and ordering.
    [Column((int)SqlDbType.Int)]
    [AllowedToFilter]
    [AllowedToOrder]
    public int LoyaltyPoints { get; set; }

    // Allows both filtering and ordering.
    [Column((int)SqlDbType.DateTime)]
    [AllowedToFilter]
    [AllowedToOrder]
    [DefaultOrder] // Acts as the default sort field if no "order" is specified.
    public DateTime CreatedAt { get; set; }
}
```

# Keyset-based pagination example

This example shows how to define a report entity suitable for keyset pagination. It uses `[KeysetPaginationKey]` to identify the column(s) that determine the position of the next page in the result set.

```csharp
public class Customer : IReportEntity {
    // Maps to the "Id" column in SQL. Not filterable or sortable.
    [Column((int)SqlDbType.Int)]
    [KeysetPaginationKey] // Used as the key for keyset pagination.
    public int Id { get; set; }

    // Maps to the "FullName" column in SQL.
    // Allows filtering and ordering by "Name" in the query.
    [Column((int)SqlDbType.VarChar, name: "FullName")]
    [AllowedToFilter]
    [AllowedToOrder]
    public string Name { get; set; }

    // Filterable column, maps directly to "Address".
    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    public string Address { get; set; }
    
    // Filterable column, maps directly to "Email".
    [Column((int)SqlDbType.VarChar)]
    [AllowedToFilter]
    public string Email { get; set; }

    // Allows both filtering and ordering.
    [Column((int)SqlDbType.Int)]
    [AllowedToFilter]
    [AllowedToOrder]
    public int LoyaltyPoints { get; set; }

    // Allows both filtering and ordering.
    [Column((int)SqlDbType.DateTime)]
    [AllowedToFilter]
    [AllowedToOrder]
    public DateTime CreatedAt { get; set; }
}
```