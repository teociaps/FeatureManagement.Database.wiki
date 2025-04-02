**.NET Feature Management Database** allows you to manage feature definitions stored in a database.

The built-in `DatabaseFeatureDefinitionProvider` retrieves these definitions and converts them into `FeatureDefinition` objects used by the feature management system.

This setup relies on an implementation of the `IFeatureStore` interface to access the database.

## Core Components

### Entities

Two primary entities are pre-configured for database feature management:

- **Feature**: represents a feature with its associated settings. Each feature has a unique name, a requirement type, and a collection of settings that define how the feature is enabled or disabled.

- **FeatureSettings**: contains the settings for a feature and these define the conditions under which a feature is enabled.
  The condition parameters are stored in JSON format and based on Feature Management [built-in feature filter][Feature Management built-in filters] or [contextual feature filter][Feature Management contextual filters] configuration, and can include [custom feature filter][Feature Management custom filters] configuration.

#### Example Entity Configuration

Suppose you want to define a feature that is enabled for 50% of the users.
Here is an example of how you can define such a feature and its settings:

```csharp
// Create a new feature with percentage-based targeting
var newFeature = new Feature
{
    Id = Guid.NewGuid(),
    Name = "NewFeature",
    RequirementType = RequirementType.Any,  // Any requirement can enable the feature
    Settings = new List<FeatureSettings>
    {
        new FeatureSettings
        {
            Id = Guid.NewGuid(),
            FilterType = FeatureFilterType.Percentage,
            Parameters = "{\"Value\":50}"  // 50% of users will see this feature
        }
    }
}

// Add to your data store
await featureStore.AddFeatureAsync(newFeature);
```

### Feature Store

The `IFeatureStore` interface is the core abstraction for retrieving feature data from a database.
Implement this interface to connect to your specific database (e.g., SQL Server, MongoDB, etc.).

```csharp
public class MyFeatureStore : IFeatureStore
{
    private readonly MyDbContext _dbContext;
    
    public MyFeatureStore(MyDbContext dbContext)
    {
        _dbContext = dbContext;
    }
    
    public async Task<IReadOnlyCollection<Feature>> GetFeaturesAsync()
    {
        return await _dbContext.Features
            .Include(f => f.Settings)
            .ToListAsync();
    }
    
    public async Task<Feature> GetFeatureAsync(string featureName)
    {
        return await _dbContext.Features
            .Include(f => f.Settings)
            .FirstOrDefaultAsync(f => f.Name == featureName);
    }
}
```

See [built-in database implementations](Packages) for ready-to-use implementations.

## Service Registration

Database feature management relies on .NET Core dependency injection.
You can register the necessary services with a single line of code:

```csharp
services.AddDatabaseFeatureManagement<MyFeatureStore>();
```

> [!NOTE]
> In the context of database solutions, the feature management services will be added as scoped services.

> [!IMPORTANT]
> To use database feature management, you need to register an implementation of **IFeatureStore**.

## Configuring Caching

Enhance performance and reduce database load using `WithCacheService`:

### Default Caching Configuration

```csharp
services.AddDatabaseFeatureManagement<MyFeatureStore>()
    .WithCacheService();
```

> By default, the inactive cache will be removed after 30 minutes.

### Custom Cache Configuration

```csharp
services.AddDatabaseFeatureManagement<MyFeatureStore>()
    .WithCacheService(options =>
    {
        options.SlidingExpiration = TimeSpan.FromMinutes(10);
        options.AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1);
    });
```

### Configuration-Based Caching

```csharp
var cacheConfiguration = Configuration.GetSection(FeatureCacheOptions.Name);
services.AddDatabaseFeatureManagement<MyFeatureStore>()
        .WithCacheService(cacheConfiguration);
```

And in your `appsettings.json`:

```json
{
  "FeatureCacheOptions": {
    "AbsoluteExpirationRelativeToNow": "01:00:00",
    "SlidingExpiration": "00:30:00"
  }
}
```

## Advanced Cache Configuration

The cache keys have a prefix (**FMDb\_**) defined in the options (`FeatureCacheOptions.CachePrefix`). By default:

|     | Single feature | All features  |
| --- | -------------- | ------------- |
| Key | FMDb_MyFeature | FMDb_features |

Note that _"features"_ can be overridden when configuring cache. So you can have `"FMDb_<your-custom-cache-key>"`.

See the `FeatureCacheOptions` class for more cache-related settings.

> [!WARNING]
> Cache does not auto-refresh when feature values update directly in the database. Handle cache invalidation appropriately.

> [!IMPORTANT]
> When using .NET 9, cache entries will automatically leverage the unified caching approach of `HybridCache`. This provides multi-level caching with in-memory and distributed cache support out of the box. The expiration settings from `FeatureCacheOptions` (like `SlidingExpiration` and `AbsoluteExpirationRelativeToNow`) are automatically applied to the cache entries. This optimization happens transparently in the `CachedFeatureStore` implementation, requiring no additional configuration from you.

## Next Steps

- Learn how to [consume feature flags](Consumption) in your application
- Explore the different [database providers](Database-Providers-Entity-Framework-Core)
- Check the available [packages](Packages)

[Feature Management built-in filters]: https://learn.microsoft.com/azure/azure-app-configuration/feature-management-dotnet-reference#built-in-feature-filters
[Feature Management contextual filters]: https://learn.microsoft.com/azure/azure-app-configuration/feature-management-dotnet-reference#contextual-feature-filters
[Feature Management custom filters]: https://learn.microsoft.com/azure/azure-app-configuration/feature-management-dotnet-reference#implementing-a-feature-filter
