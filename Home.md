Welcome to the AspNet-WebApi wiki!

## Cross-Origin Resource Sharing (CORS)

*Quote from an [MDN article](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)*:
> Cross-Origin Resource Sharing (CORS) is a mechanism that uses additional HTTP headers to tell a browser to let a web application running at one origin (domain) have permission to access selected resources from a server at a different origin. A web application makes a cross-origin HTTP request when it requests a resource that has a different origin (domain, protocol, and port) than its own origin.

By default, all origins are allowed. You can set up origin by uncommenting [this](https://github.com/drwatson1/AspNet-WebApi/blob/43f7473eb5a8980c4d082e11a3605f350a2d06bd/ProjectTemplates/AspNet.WebApi/ReferenceProject/ReferenceProject/Web.config#L21) line in web.config. To specify more than one origin split them by semicolon.

For example:

```xml
  <appSettings>
    <add key="allowed-origins" value="http://localhost:5000; https://api.some-domain.com"/>
  </appSettings>
```

If you want more control you can adjust CORS-policy in [App_Start/CorsConfig.cs](AspNet-WebApi/ProjectTemplates/AspNet.WebApi/ReferenceProject/ReferenceProject/App_Start/CorsConfig.cs).

More information can be found [here](http://benfoster.io/blog/aspnet-webapi-cors).
## Dependency Injection

[Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) is a technique 
This project uses [Autofac](https://autofaccn.readthedocs.io/en/latest/) as [IoC Container](https://martinfowler.com/articles/injection.html)