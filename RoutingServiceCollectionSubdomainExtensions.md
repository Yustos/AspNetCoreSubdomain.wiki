### RoutingServiceCollectionSubdomainExtensions
**Namespace:** Microsoft.Extensions.DependencyInjection

Contains methods injecting subdomain dependencies into IServiceCollection
## Methods

|   Name|   Description|
|---|---|
|  AddSubdomains()| Injects subdomain dependencies into routing middleware|


## Usage

```csharp
// Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    // ...
    services.AddSubdomains();
    services.AddMvc();
}
```