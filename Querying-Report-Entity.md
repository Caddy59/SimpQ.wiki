SimpQ supports dynamic filtering, ordering, selection, and pagination using a compact and extensible format.

# Request Format

All query types (basic, offset, and keyset) are based on the same core structure:

```json
{
  "select": [ { "field": "Name" }, { "field": "Email" }, { "field": "CreatedAt" } ],
  "filters": {
    "logic": "and",
    "conditions": [
      { "field": "Address", "operator": "contains", "value": "New York" },
      { "field": "LoyaltyPoints", "operator": "greater_equals", "value": 100 }
    ]
  },
  "order": [ { "field": "CreatedAt", "direction": "desc" } ]
}
```

# Filter Structure

Filters are defined using a recursive format:

## `FilterCondition`

```json
{ "field": "Email", "operator": "is_null" }
```

## `FilterGroup`

```json
{
  "logic": "or",
  "conditions": [
    { "field": "LoyaltyPoints", "operator": "less", "value": 50 },
    {
      "logic": "and",
      "conditions": [
        { "field": "Address", "operator": "contains", "value": "CA" },
        { "field": "Email", "operator": "is_not_null" }
      ]
    }
  ]
}
```

Filter nesting is controlled by the `MaxFilterNestingLevel` option (default: 2).

## Supported Filter Operators

### Comparison Operators

| Operator         | Description                      | Value Required | Supported Types           | Notes                                                    |
|------------------|----------------------------------|----------------|----------------------------|----------------------------------------------------------|
| `equals`         | Equal                            | ✅             | text, number, date, guid, boolean |                              |
| `not_equals`     | Not equal                        | ✅             | text, number, date, guid, boolean |                                                        |
| `greater`        | Greater than                     | ✅             | text, number, date, guid   |                                |
| `greater_equals` | Greater than or equal to         | ✅             | text, number, date, guid   |                                                        |
| `less`           | Less than                        | ✅             | text, number, date, guid   |                                                        |
| `less_equals`    | Less than or equal to            | ✅             | text, number, date, guid   |                                                        |
| `between`        | Between two values               | ✅             | number, date               | Use a 2-item array: `[min, max]` (e.g. `[100, 300]`)                         |
| `not_between`    | Not between two values           | ✅             | number, date               | Use a 2-item array: `[min, max]` (e.g. `[100, 300]`)                                                      |
| `in`             | Value is in a list               | ✅             | text, number, date, guid, boolean | Must be an array (e.g. `["Martha", "Benjamin"]`)     |
| `not_in`         | Value is not in a list           | ✅             | text, number, date, guid, boolean               | Must be an array (e.g. `["Martha", "Benjamin"]`)                                                      |
| `is_null`        | Field is null                    | ❌             | text, number, date, guid, boolean                  | `value` must be omitted               |
| `is_not_null`    | Field is not null                | ❌             | text, number, date, guid, boolean                  | `value` must be omitted                                                       |
| `contains`       | Field contains substring         | ✅             | text                       | SQL `LIKE '%value%'`                                    |
| `not_contains`   | Field does not contain substring | ✅             | text                       | SQL `NOT LIKE '%value%'`                                |
| `starts_with`    | Field starts with value          | ✅             | text                       | SQL `LIKE 'value%'`                                     |
| `ends_with`      | Field ends with value            | ✅             | text                       | SQL `LIKE '%value'`                                     |

> 🔎 **Type Categories Used in the Table**
>
> - **text**: `string`, `char`
> - **number**: `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `Int128`, `UInt128`, `float`, `double`, `decimal`
> - **date**: `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`
> - **boolean**: `bool`
> - **guid**: `Guid`

### Logical Operators

| Operator | Description              |
|----------|--------------------------|
| `and`    | Combine multiple filters |
| `or`     | Alternative filters      |

# Ordering

Ordering instructions are sent as a list of fields:

```json
[
  { "field": "LoyaltyPoints", "direction": "desc" },
  { "field": "CreatedAt", "direction": "asc" }
]
```

- Fields must be marked with `[AllowedToOrder]`.
- Default direction is `"asc"` if omitted.

## Sort Directions

| Operator   | Description       |
|------------|------------------|
| `asc`      | Ascending order   |
| `desc`     | Descending order  |

# Selecting Fields

You can reduce the result payload by specifying which fields to return:

```json
"select": [
  { "field": "Name" },
  { "field": "Email" },
  { "field": "CreatedAt" }
]
```

If omitted, **all columns** (those decorated with `[Column]`) will be returned.

> ⚠️ When you select only a subset of fields, any property **not included** in the `select` list will be populated with its **default value** (e.g., `null` for reference types, `0` for numbers, `false` for booleans).  
> These properties are not removed from the result — they are returned as part of the object, but uninitialized.

# Pagination Modes

SimpQ supports two types of pagination: **offset-based** and **keyset-based**. Each has different characteristics and requirements depending on the use case.

## Offset-based Pagination

Offset-based pagination is ideal when users need to jump between arbitrary pages (e.g., page 5, page 10). It's simple to implement but may become inefficient for large datasets due to skipped rows.

**Additional fields required:**

- `page` (int): 1-based index of the page to retrieve.
- `pageSize` (int): Number of results per page.

> ⚠️ Requires at least one field to be decorated with `[DefaultOrder]` in the report entity class.

## Keyset-based Pagination

Keyset-based pagination (also known as cursor-based) is recommended when you need stable and efficient paging through large, sorted datasets. It uses the values of key fields to determine the position of the next page.

**Additional fields required:**

- `next` (object): Dictionary of the last seen key values from the previous page.
- `isDescending` (bool): Defines sort direction. Default is `true`.
- `pageSize` (int): Number of results per page.

> ⚠️ Requires at least one field to be decorated with `[KeysetPaginationKey]`. Multiple keys can be defined using the `priority` property to specify order.

# Examples

## Offset-based query

This query searches for customers whose name contains "John" and have at least 100 loyalty points. It sorts results by creation date in descending order and fetches the first page of 10 results.

```json
{
  "filters": {
    "logic": "and",
    "conditions": [
      { "field": "Name", "operator": "contains", "value": "John" },
      { "field": "LoyaltyPoints", "operator": "greater_equals", "value": 100 }
    ]
  },
  "order": [
    { "field": "CreatedAt", "direction": "desc" }
  ],
  "page": 1,
  "pageSize": 10
}
```

## Keyset-based query

This query retrieves customers whose email is not null, sorted by `CreatedAt` in descending order. It uses a keyset pagination cursor (`next`) pointing to the last seen `CreatedAt` value from the previous page.

```json
{
  "filters": {
    "logic": "and",
    "conditions": [
      { "field": "Email", "operator": "is_not_null" }
    ]
  },
  "next": { "CreatedAt": "2024-05-01T00:00:00Z" },
  "isDescending": true,
  "pageSize": 25
}
```

> 💡 Be sure that the fields in your query match those configured with SimpQ attributes (`[Column]`, `[AllowedToFilter]`, etc.). Invalid or unsupported fields will result in runtime exceptions.
