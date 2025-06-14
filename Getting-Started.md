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