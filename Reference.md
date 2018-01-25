# RoutingServiceCollectionSubdomainExtensions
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

# RoutingServiceCollectionSubdomainExtensions
**Namespace:** Microsoft.AspNetCore.Builder

Contains subdomain extension methods for IRouteBuilder interface.

## Methods

### Methods handling routes with parameter in subdomain
|   Name|
|---|
|  MapSubdomainRoute(hostnames, name, subdomain, template)|
|  MapSubdomainRoute(hostnames, name, subdomain, template, defaults)|
|  MapSubdomainRoute(hostnames, name, subdomain, template, defaults, object constraints)|
|  MapSubdomainRoute(hostnames, name, subdomain, template, defaults, object constraints, object dataTokens)|

### Methods handling routes expecting only virtual path
|   Name|
|---|
|  MapSubdomainRoute(hostnames, name, template)|
|  MapSubdomainRoute(hostnames, name, template, defaults)|
|  MapSubdomainRoute(hostnames, name, template, defaults, object constraints)|
|  MapSubdomainRoute(hostnames, name, template, defaults, object constraints, object dataTokens)|


### Parameters
|   Name| Type|  Description|
|---|---|---|
|  hostnames| string[]|Hostnames which should be recognized by application.|
|name|string|The name of the route.|
|subdomain|string|The subdomain pattern of the route.|
|template|string|The URL pattern of the route.|
|defaults|object|An object that contains default values for route parameters. The object's properties represent the names and values of the default values.|
|constraints|object|An object that contains constraints for the route. The object's properties represent the names and values of the constraints.|
|dataTokens|object|An object that contains data tokens for the route. The object's properties represent the names and values of the data tokens.|

## Usage

```csharp
public void Configure(IApplicationBuilder app)
{
    //...
    app.UseMvc(routes =>
    {
        var hostnames = new[] { "localhost:54575" };

        routes.MapSubdomainRoute(
            hostnames,
            "TenantInSubdomain",
            "{tenant}",
            "{controller}/{action}",
            new { controller = "Home", action = "Index" });

        routes.MapRoute(
            hostnames,
            "DefaultRoute",
            "{controller}/{action}/{id?}",
            new { controller = "Home", action = "Index" });
    });
}
```