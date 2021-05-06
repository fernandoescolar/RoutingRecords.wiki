Create a new web project:

```bash
mkdir MyApp
cd MyApp
dotnet new web
```

First of all, you have to add `RoutingRecords` package reference to your project:

```bash
dotnet add package RoutingRecords
```

Then you have two choices:

## Single source code file

Delete all .cs files and add a new one with this content:

```csharp
using RoutingRecords;

new ApiApp().Run();

record Hello() : Get("/", (req, res) =>
   res.SendAsync("Hello World!"));
```

And test your application:

```bash
dotnet run
```

> **Disclaimer**: this solution is great for quick little APIs. But its use is not recommended in production applications.

## Traditional way

In the StartUp file you have to call `AddRouteRecords` in the `ConfigureServices` and `MapRouteRecords` in the enpoints mapping section:

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using RoutingRecords;

namespace SampleApp
{
  public class Startup
  {
    public void ConfigureServices(IServiceCollection services)
    {
      services.AddRouteRecords(typeof(Startup).Assembly);
    }

    public void Configure(IApplicationBuilder app)
    {
      app.UseRouting();
      app.UseEndpoints(endpoints => endpoints.MapRouteRecords());
    }
  }
}
```

Now you can create a new file with your route `record`:

```csharp
using RoutingRecords;

namespace SampleApp.Api
{
  public record Hello()
    : Get("/", (req, res) =>
        res.SendAsync("Hello World!"));
}
```

Finally test your application:

```bash
dotnet run
```
