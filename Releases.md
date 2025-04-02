# Release History

This page documents the release history of the .NET Feature Management Database packages.

## Current Version: v1.0.1

> Released with important fixes for cache serialization and package updates

### What's Changed in v1.0.1
- Fixed cache serialization when using Entity Framework feature store ([PR #45](https://github.com/teociaps/FeatureManagement.Database/pull/45))
- Upgraded package dependencies to latest versions ([PR #46](https://github.com/teociaps/FeatureManagement.Database/pull/46))

<hr>

<details>
<summary><b>Previous Releases</b></summary>

## v1.0.0 - Initial Release

> First stable release with full database provider integrations

### Major Features
- Core database abstractions and interfaces
- Complete Entity Framework Core integration with:
  - SQL Server
  - SQLite
  - PostgreSQL
  - MySQL
- Dapper integration for lightweight data access
- MongoDB integration for document databases
- NHibernate integration for ORM flexibility
- Azure Cosmos DB integration for cloud-native applications

### Key Capabilities
- Store and retrieve feature flags in your preferred database
- Flexible caching to improve performance
- Seamless integration with Microsoft.FeatureManagement
- ASP.NET Core support for MVC and Razor Pages
- Customizable data access implementations

</details>

## Contributing
For issues, feature requests, or contributions, please visit our [GitHub repository](https://github.com/teociaps/FeatureManagement.Database).