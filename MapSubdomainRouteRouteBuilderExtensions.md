### RoutingServiceCollectionSubdomainExtensions
**Namespace:** Microsoft.Extensions.DependencyInjection

Contains methods injecting subdomain dependencies into IServiceCollection
## Methods

|   Name|   Description|
|---|---|
|  AddSubdomains(services)| Injects subdomain dependencies into routing middleware|

### Parameters

|   Name| Type|  Description|
|---|---|---|
|  services| IServiceCollection| Services to inject to|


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