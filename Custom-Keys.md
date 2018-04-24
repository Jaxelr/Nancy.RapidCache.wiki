# Defining custom keys for requests.

By default the Default Cache Generator allows you to key by certain options of the request([[See this link|Default-Keys]]), but if those weren't necessary as granular as required for your requests, Rapid.Cache allows you to extend to your needs the interface of key generator with a very simplistic interface:

``` c#
public interface ICacheKeyGenerator
{
        string Get(Request request);
}
```

Here is a sample usage:

``` c# 
    public class MyCustomGenerator : ICacheKeyGenerator
    {
        public string Get(Request request)
        {
            if (request.Headers is RequestHeaders header)
            {
                if (header.Any(x => x.Key == "Cacheable"))
                {
                    return request.Url;
                }
            }
            return null;
        }
    }
```

This key would allow to cache only requests that contain the header "cacheable". The flexibility of Nancy allows us to get creative with the caching definition as needed.

