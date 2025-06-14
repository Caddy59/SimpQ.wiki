# Implement `IReportEntity`

To configure a model class as a report entity, start by implementing the `IReportEntity` interface. This is a marker interface — it doesn’t require any methods or properties to be implemented.

# Attributes

Once your class implements `IReportEntity`, decorate its properties using the attributes below to control how SimpQ will generate queries for filtering, sorting, and pagination.

| Attribute | Description | Notes |
|----------|-------------|-------|
| `Column(int dbType, string? name = null)` | Maps the property to a specific SQL column and its type. | `dbType` should be the integer value of a database type enum (e.g., SQL Server `SqlDbType.Int` → `8`). While SimpQ is agnostic to the enum source, consistency is expected across the project.<br>`name` is optional — defaults to the property name. |
| `DefaultOrder(int priority = 0, OrderDirection direction = Ascending)` | Defines the default sort order if none is provided in the query. | Required when using offset pagination.<br>You can declare multiple default order columns, but be sure to set the `priority` to control the evaluation order. |
| `KeysetPaginationKey(int priority = 0)` | Declares the property as a keyset pagination key field. | Required when using keyset pagination.<br>You can declare multiple keyset keys, and `priority` determines their sorting precedence. |
| `AllowedToFilter` | Marks the property as filterable in queries. | Used for `filter.field` in incoming JSON. |
| `AllowedToOrder` | Marks the property as sortable in queries. | Used for `order.field` in incoming JSON. |

> ⚠️ **Important:** SQL column names and data types must match the `[Column]` attributes. Mismatches will cause runtime mapping errors.

# Offset-based pagination



# Keyset-based pagination



