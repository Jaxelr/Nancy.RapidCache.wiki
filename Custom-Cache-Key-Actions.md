# Enable custom keys for custom actions

For certain scenarios, the flexibility of taking custom actions on the cache is allowed, these must be enable from the definition

## Enable Disabled cache requests

In order to disable RapidCache on specific requests, you can add a clause on the bootstrapping definition:

```c#
using Nancy.RapidCache.Extensions;
using Nancy.Routing;
using Nancy.TinyIoc;
using Nancy.Bootstrapper;

namespace MyCustomWebApp
{
    public class ApplicationBootrapper : DefaultNancyBootstrapper
    {
        protected override void ApplicationStartup
        (TinyIoCContainer container, IPipelines pipelines)
        {
            base.ApplicationStartup(container, pipelines);
            this.EnableRapidCache(container.Resolve<IRouteResolver>(), 
                 ApplicationPipelines);

            //Enable the ability to disable the cache per request by adding a query string param
            this.EnableCacheDisableKey();
        }
    }
}
```

By default the query string param to be used is http://yoururl?rapidcachedisabled=true but the key value can be customized on the definition by passing a string argument for the key.

```C#
            this.EnableCacheDisableKey("DisableMe");
```

This would transform the disable key per request to http://yoururl?disableme=true.
