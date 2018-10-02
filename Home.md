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

[Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) is a form of [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) that supports the [dependency inversion design principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle).  
This project uses [Autofac](https://autofaccn.readthedocs.io/en/latest/) as an [IoC Container](https://martinfowler.com/articles/injection.html) but it can be replaced with any other if you will.

First, you should configure the container. It can be done in [RegisterServices](https://github.com/drwatson1/AspNet-WebApi/blob/43f7473eb5a8980c4d082e11a3605f350a2d06bd/ProjectTemplates/AspNet.WebApi/ReferenceProject/ReferenceProject/App_Start/AutofacConfig.cs#L45) method in [App_Start/AutofacConfig.cs](https://github.com/drwatson1/AspNet-WebApi/blob/master/ProjectTemplates/AspNet.WebApi/ReferenceProject/ReferenceProject/App_Start/AutofacConfig.cs) file.

For example:

```csharp
builder.RegisterType<FileStore>().As<IFileStore>().SingleInstance();
builder.RegisterType<ImageMetadataLoader>().As<IImageMetadataLoader>();
builder.RegisterType<ImageRotationService>().AsSelf();
```
Second, you typically use registered types and interfaces in constructors of your controllers. One service can use another that way of course.

For more complex scenarios and examples see the [official documentation](https://autofaccn.readthedocs.io/en/latest/).

```csharp
IImageMetadataLoader MetadataLoader { get; }

public ProductsController(IImageMetadataLoader metadataLoader)
{
    MetadataLoader = metadataLoader ?? throw new ArgumentNullException(nameof(metadataLoader));
}
```

`metadataLoader` parameter will be autowired by the container.

You can read more on this in the [official Autofac documentation](https://autofaccn.readthedocs.io/en/latest/).

## Automapper

This is an extremely useful library to solve one of the most frequent problem when writing Web-services.

*Quote from the [official site](https://automapper.org/):*
> AutoMapper is a simple little library built to solve a deceptively complex problem - getting rid of code that mapped one object to another

