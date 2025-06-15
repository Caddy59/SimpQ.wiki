- **[Home](Home)**

- **[Getting Started](Getting-Started)**
  - [Installation](Getting-Started#installation)
    - [Add the NuGet Package](Getting-Started#add-the-nuget-package)
    - [Register Services](Getting-Started#register-the-sql-server-implementation)
    - [Enable Filter Deserialization](Getting-Started#enable-filter-deserialization)
    - [Customize with SimpQOptions](Getting-Started#optional-customize-simpq-with-simpqoptions)
  - [Usage](Getting-Started#usage)
    - [Define a Report Entity](Getting-Started#usage)
    - [Execute Queries](Getting-Started#execute-queries)

- **[Configuring Report Entity](Configuring-Report-Entity)**
  - [Implement IReportEntity](Configuring-Report-Entity#implement-ireportentity)
  - [Attributes](Configuring-Report-Entity#attributes)
  - [Offset-based pagination example](Configuring-Report-Entity#offset-based-pagination-example)
  - [Keyset-based pagination example](Configuring-Report-Entity#keyset-based-pagination-example)

- **[Consuming Report Entity](Consuming-Report-Entity)**
  - [Dependency Injection](Consuming-Report-Entity#dependency-injection)
  - [Offset-based Pagination](Consuming-Report-Entity#offset-based-pagination)
  - [Keyset-based Pagination](Consuming-Report-Entity#keyset-based-pagination)
  - [Methods and Overloads](Consuming-Report-Entity#methods-and-overloads)
  - [Request Models](Consuming-Report-Entity#request-models)
  - [Response Models](Consuming-Report-Entity#response-models)

- **[Querying Report Entity](Querying-Report-Entity)**
  - [Request Format](Querying-Report-Entity#request-format)
  - [Filter Structure](Querying-Report-Entity#filter-structure)
    - [FilterCondition](Querying-Report-Entity#filtercondition)
    - [FilterGroup](Querying-Report-Entity#filtergroup)
    - [Supported Filter Operators](Querying-Report-Entity#supported-filter-operators)
      - [Comparison Operators](Querying-Report-Entity#comparison-operators)
      - [Logical Operators](Querying-Report-Entity#logical-operators)
  - [Ordering](Querying-Report-Entity#ordering)
    - [Sort Directions](Querying-Report-Entity#sort-directions)
  - [Selecting Fields](Querying-Report-Entity#selecting-fields)
  - [Examples](Querying-Report-Entity#examples)
    - [Offset-based query](Querying-Report-Entity#offset-based-query)
    - [Keyset-based query](Querying-Report-Entity#keyset-based-query)