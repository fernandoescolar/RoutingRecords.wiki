It is an object that creates a web application host with a default configuration. It allows you write a fast single file API.

When you write:

```csharp
new ApiApp()
  .ConfigureServices(services => /* Configure your services */)
  .Configure( (app, env) => /* Configure your application */)
  .Run();
```

Is the same than:

```csharp
CreateHostBuilder(args).Build().Run();

static IHostBuilder CreateHostBuilder(string[] args) =>
	Host.CreateDefaultBuilder(args)
		.ConfigureWebHostDefaults(webBuilder =>
		{
			webBuilder.UseStartup<Startup>();
		});

class Startup
{
  public void ConfigureServices(IServiceCollection services)
  {
    /* Configure your services */
    services.AddRouteRecords();
  }

  public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
  {
    if (env.IsDevelopment())
    {
      app.UseDeveloperExceptionPage();
    }

     /* Configure your application */

    app.UseRouting();
    app.UseEndpoints(endpoints => endpoints.MapRouteRecords());
  }
}
```

## Authorization

RoutingRoutes is fully integrated with the Asp.Net authorization framework. You can add a global policy with an authorization requirement for all endpoints:

```csharp
public void ConfigureServices(IServiceCollection services)
{
  services.AddRouteRecords();

  services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
          .Add...(options => { ... });

  services.AddAuthorization(options =>
  {
      options.FallbackPolicy = new AuthorizationPolicyBuilder()
                                     .RequireAuthenticatedUser()
                                     .Build();
  });
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
  app.UseRouting();
  app.UseAuthorization();
  app.UseEndpoints(endpoints => endpoints.MapRouteRecords());
}
```

In the same way you get a `IEndpointConventionBuilder` when you register an endpoint, when you map objects of type `RouteRecord`, you get an object of type:

- `IRecordEndpointConventionBuilder` for one record map call (`MapRouteRecord`).
- `IRecordEndpointConventionBuilderCollection` for multiple records map call (`MapRouteRecords`).

```csharp
interface IRecordEndpointConventionBuilder
  : IEndpointConventionBuilder
{
  Type RouteRecordType { get; }
}

interface IRecordEndpointConventionBuilderCollection
  : IEndpointConventionBuilder, IEnumerable<IRecordEndpointConventionBuilder>
{
}
```

So you can use the convention builders for each `RouteRecord`:

```csharp
public void ConfigureServices(IServiceCollection services)
{
  services.AddRouteRecords();

  services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
          .Add...(options => { ... });

  services.AddAuthorization();
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
  app.UseRouting();
  app.UseAuthorization();
  app.UseEndpoints(endpoints
        => endpoints.MapRouteRecords()
                    .Where(x => x.RouteRecordType.IsNot<Hello>())
                    .ToList()
                    .ForEach(y => y.RequireAuthorization()));
}
```