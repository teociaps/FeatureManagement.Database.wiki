For easy integration with MongoDB, you can use the `FeatureManagement.Database.MongoDB` package.
This package provides:

- A default `FeatureStore` implementation of the `IFeatureStore` interface, which can be extended as needed.
- An `IMongoDBConnectionFactory` for creating database connections with default implementation.

## Installation

First, install the package:

```sh
dotnet add package FeatureManagement.Database.MongoDB
```

## Basic Setup

Use the default `MongoDBConnectionFactory` and configure the services:

```csharp
services.AddDatabaseFeatureManagement<FeatureStore>()
    .UseMongoDB(options => 
    {
        options.ConnectionString = "mongodb://localhost:27017";
        options.DatabaseName = "FeatureManagement";
        options.FeaturesCollectionName = "Features";
    });
```

## Advanced Configuration

### Using IConfiguration

```csharp
services.AddDatabaseFeatureManagement<FeatureStore>()
    .UseMongoDB(Configuration.GetSection("MongoDBOptions"));
```

With corresponding appsettings.json:

```json
{
  "MongoDBOptions": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "FeatureManagement",
    "FeaturesCollectionName": "Features"
  }
}
```

### Custom Connection Factory

Implement your own MongoDB connection factory:

```csharp
public class MyMongoDBConnectionFactory : IMongoDBConnectionFactory
{
    private readonly IMongoClient _client;
    private readonly string _databaseName;
    
    public MyMongoDBConnectionFactory(string connectionString, string databaseName)
    {
        _client = new MongoClient(connectionString);
        _databaseName = databaseName;
    }
    
    public IMongoDatabase GetDatabase()
    {
        return _client.GetDatabase(_databaseName);
    }
    
    public IMongoCollection<Feature> GetFeaturesCollection()
    {
        return GetDatabase().GetCollection<Feature>("CustomFeatures");
    }
}
```

Then register it with your services:

```csharp
// Register custom factory
services.AddSingleton<IMongoDBConnectionFactory>(_ => 
    new MyMongoDBConnectionFactory("mongodb://localhost:27017", "MyFeatureDb"));

// Use the registered factory
services.AddDatabaseFeatureManagement<FeatureStore>()
    .UseMongoDB();
```

## Document Mapping

MongoDB feature documents are structured as follows:

```json
{
  "_id": "ObjectId(\"60d5ec9f9c8a1c8e0c6e9c82\")",
  "Name": "BetaFeature",
  "RequirementType": 1,
  "Settings": [
    {
      "_id": "ObjectId(\"60d5ec9f9c8a1c8e0c6e9c83\")",
      "FilterType": "Percentage",
      "Parameters": "{\"Value\":50}"
    },
    {
      "_id": "ObjectId(\"60d5ec9f9c8a1c8e0c6e9c84\")",
      "FilterType": "TimeWindow",
      "Parameters": "{\"Start\":\"2023-01-01T00:00:00Z\",\"End\":\"2023-12-31T23:59:59Z\"}"
    }
  ]
}
```

## Complete Example

Here's a complete example showing how to integrate MongoDB with feature management:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Register MongoDB feature management
    services.AddDatabaseFeatureManagement<FeatureStore>()
        .UseMongoDB(options => 
        {
            options.ConnectionString = Configuration.GetConnectionString("MongoDb");
            options.DatabaseName = "FeatureFlags";
            options.FeaturesCollectionName = "Features";
        })
        .WithCacheService();
    
    // Other service registrations...
}
```
