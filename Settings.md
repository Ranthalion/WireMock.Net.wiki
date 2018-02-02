# FluentMockServerSettings : generic settings
The class `FluentMockServerSettings` defines the settings which can be used to configure the WireMock.net server.

- StartAdminInterface = defines to start the admin interface ()
- AllowPartialMapping = defines if the matching should be done with exact matching or partial matching. **Partial matching** means that the best matching mapping is used for a input request. In case this setting is set to null or false, only **Exact matching** is done. This means that only when an exact 100% match is found for an input request, the response is handled. Else you get a error (404).



# ProxyAndRecordSettings : Proxy and Record

You can enable ProxyAndRecord functionality by defining the *ProxyAndRecordSettings* and by specifying an Url. See code example below.

```c#
var server = FluentMockServer.Start(new FluentMockServerSettings
{
    Urls = new[] { "http://localhost:9095/" },
    StartAdminInterface = true,
    ProxyAndRecordSettings = new ProxyAndRecordSettings
    {
        Url = "http://www.bbc.com",
        SaveMapping = true,
        SaveMappingToFile = true,
        BlackListedHeaders = new [] { "dnt", "Content-Length" }
    }
});
```

Where
* Url = The url to proxy to
* SaveMapping = Save the mapping for each request/response to the internal Mappings
* SaveMappingToFile = Save the mapping for each request/response to also file. (Note that SaveMapping must also be set to true.)
* BlackListedHeaders = Defines a list from headers which will excluded from the saved mappings.

### Example:
When you a request like `localhost:9095/earth/story/20170510-terrifying-20m-tall-rogue-waves-are-actually-real`, this request is proxied to the `bbc.com` and the mapping definition is saved to `__admin\mappings\ab38efae-4e4d-4f20-8afe-635533ec2535.json`.