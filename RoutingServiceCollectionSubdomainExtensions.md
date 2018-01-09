### RoutingServiceCollectionSubdomainExtensions
**Namespace:** Microsoft.Extensions.DependencyInjection

Contains methods injecting subdomain dependencies into IServiceCollection

## Methods
|   Name|   Description|
|---|---|
|   AddSubdomains()|   Injects subdomain dependencies into IServiceCollection|

## Usage
If you keep your services configuration in `Startup.cs` this should land in `ConfigureServices` method before `AddMvc`.
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSubdomains();
    services.AddMvc();
}
```