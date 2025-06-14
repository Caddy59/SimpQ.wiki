Once you've created a model that implements `IReportEntity`, you can use it to execute dynamic queries via the `IReportQueryRaw` service. This interface allows you to filter, sort, and paginate results from raw SQL queries.

# Dependency Injection

Inject `IReportQueryRaw` into your controller or service:

```csharp
[ApiController]
[Route("[controller]")]
public class InvoiceController(IReportQueryRaw reportQueryRaw) : ControllerBase
```
