# Technologies used for this project
## C# with .NET 8
The project is written in [C#](https://dotnet.microsoft.com/fr-fr/languages/csharp) using [.NET 8.0.](https://dotnet.microsoft.com/fr-fr/learn/dotnet/what-is-dotnet)

We needed a strongly typed, widely recognized language with excellent community support that could cope with making apis rest.
In addition, the language had to meet these constraints:
- A good working environment / development tools which supports out of the box, many features (like events, interfaces, etc.)
- Cross-platform support
- An object-oriented web server
- Language must be compatible with SDKs (like AWS S3)
- [Easily containerize the application](https://servicestack.net/posts/net8-docker-containers)
- Support dependency injection with ease
- Reliable toolchain (like type safety), making it easier to reduce runtime errors

We could also have used these languages (which meet the requirements):
- Java with Spring Boot (but it is forbidden by the client)
- TypeScript with Node.js (but it is not as strongly typed as C#)

Besides, it's a language that has already been seen and mastered by the developers of this service.

### .NET 8
We chose .NET 8 because it is the latest stable version (* was in december 2024) of .NET, and it is supported by Microsoft.
It unified the .NET platform, which was previously fragmented into .NET Framework, .NET Core, and Xamarin/Mono.
- [See what's new](https://www.codemotion.com/magazine/languages/net-8-features/)
- [Microsoft patch node](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/runtime)

We can now use the same libraries and tools for all .NET applications, which makes it easier to maintain and develop applications (and is cross-platform).

### xUnit
We chose [xUnit](https://xunit.net/) as the testing framework because it is a widely used testing framework for .NET applications with a lot of examples and documentation available online.
It is also compatible with the .NET 8 framework.

We could have used the new MSTest, but xUnit is more widely used and has more features.

- [NUnit vs. XUnit vs. MSTest: Unit Testing Frameworks](https://www.lambdatest.com/blog/nunit-vs-xunit-vs-mstest/)
- [XUnit In ASP.NET Core – What You Need To Know To Start](https://dev.to/devleader/xunit-in-aspnet-core-what-you-need-to-know-to-start-4p05)
- [Getting Started with xUnit.net - Official doc](https://xunit.net/docs/getting-started/v2/netfx/visual-studio)
- [NUnit vs xUnit vs MSTest: .NET Unit Testing Framework Comparison](https://daily.dev/blog/nunit-vs-xunit-vs-mstest-net-unit-testing-framework-comparison)

Note : *Previously, some of the solution's C# projects used NUnit, but to standardize the project and dependencies, we chose to migrate them to XUnit, as the end-to-end test project was obliged to depend on it.*

#### Moq
[Moq](https://github.com/devlooped/moq) is a **lightweight and [widely used](https://www.reddit.com/r/dotnet/comments/1ebw40n/moq_v_nsubstitute_v_fakeiteasy_nuget_download/?rdt=34821)** mocking framework for .NET, offering flexibility and ease of use.  

##### **Advantages:**  
- **Less boilerplate:** No need to manually implement fake dependencies.  
- **Powerful verification:** Supports argument validation and call tracking.  
- **Seamless integration:** Works well with dependency injection.  
- **Improved readability:** Concise and maintainable test code.  

##### **Disadvantages:**  
- **External dependency:** Requires adding the Moq package.  
- **Limited to method calls:** May not cover all testing needs, such as state-based assertions.  

##### **Alternatives:**  
- **Manual fakes**: Full control but require extra effort.  
- **Other frameworks (e.g., NSubstitute)**: Simpler syntax but fewer features and less used.

Moq is ideal when testing behavior-driven components and is the standard when used with XUnit.

- [Moq vs NSubstitute vs FakeItEasy - Which one to choose?](https://blog.elmah.io/moq-vs-nsubstitute-vs-fakeiteasy-which-one-to-choose/)
- [Looking for the best opensource Mocking framework for .net](https://stackoverflow.com/questions/807646/looking-for-the-best-opensource-mocking-framework-for-net)

### Logging with Serilog
We chose [Serilog](https://serilog.net/) as the logging library because it is a popular and versatile logging library for .NET applications.
We wanted a logging library that could easily integrate with .NET applications using the standard [ILogger interface from the standard library](https://learn.microsoft.com/fr-fr/dotnet/api/microsoft.extensions.logging.ilogger?view=net-9.0-pp), has a support for ASP.net, can log in a structured format, and has a large support of sinks (e.g., console, file, database, etc.).
We compared it with other logging libraries like [NLog](https://dotnettutorials.net/lesson/serilog-vs-nlog-in-asp-net-core-web-api/) and [log4net](https://blog.elmah.io/serilog-vs-log4net/), but Serilog was the best choice for our project.
If we don't wanted to rely on an external dependency, we could have used the default logging library from .NET and implement our own file sink, but it would have been more work (additional code to maintain, need to manually implement file logging, structured logging and log rotation).
#### Advantages of Serilog:
- One of the best [documentation and community support](https://towardsdev.com/choosing-the-right-logging-framework-for-your-net-application-serilog-vs-log4net-vs-nlog-6c1bd87487e7)
- Light and simple to use and configure (Seamless integration with Microsoft.Extensions.Logging)
- Extensible
- Structured logging
- Large number of sinks
#### Disadvantages of Serilog:
- Add a dependency to the project
- Performance overhead (negligible)
- Limited Built-in Sinks (we need an additional package for file logging)
- Serilog's file sink (Serilog.Sinks.File) provides basic log file management (e.g., rolling files by date or size), but it may not cover all edge cases (e.g., custom retention policies).
- Dependency on Newtonsoft.Json (but it is already used in the project)

### ASP.NET Core
We chose ASP.NET Core as the web server because it is a widely used web server for .NET applications with a lot of examples and documentation available online.

Plus, it already contains a lot of features out of the box, like **dependency injection**, middleware, auto documentation (like with Swagger pre-configured out of the box), routing and the architecture makes it very flexible to adapt to design patterns like MVC, MVVM, etc.

Even better, there are a lot of examples to create microservices with it.

**Warning**: *Although we could have used the new .NET 8 minimal APIs, we chose to use ASP.NET Core because it is more mature and has more features out of the box. This makes it easier to develop BUT also heavier in terms of resources, making it less efficient than lighter alternatives for small, microservices applications.

Additionnal sources
- https://stackshare.io/stackups/c-sharp-vs-spring-boot
- https://www.reddit.com/r/dotnet/comments/10yw4jp/religious_topic_net_corec_vs_nodejstypescript_for/
- https://stackshare.io/stackups/dot-net-core-vs-nodejs-vs-spring-boot
- https://www.linkedin.com/pulse/nodejs-api-vs-net-core-amit-khese-9cv9f
- https://dotnet.microsoft.com/en-us/apps/aspnet/apis
- https://www.linkedin.com/pulse/aspnet-core-vs-java-spring-boot-comprehensive-george-lebbos
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices?view=aspnetcore-9.0

### Newtonsoft.Json

We use [**Newtonsoft.Json**](https://www.newtonsoft.com/json) instead of the default [JsonSerializer](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonserializer?view=net-9.0) from the .NET standard library. Here are the reasons why we chose it:

- **[Mature Ecosystem & Proven Reliability](https://www.linkedin.com/pulse/newtonsoftjson-vs-systemtextjson-developers-vinod-singh-rautela-r7gkc)**: Newtonsoft.Json has been around longer and provides extensive documentation and community support.
- **[Advanced Features](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/migrate-from-newtonsoft?pivots=dotnet-9-0)**: It offers robust features such as custom converters, advanced serialization settings, and flexible handling of polymorphic types, which are critical for our project (especially when dealing with dynamic untyped inputs).
- **Better Non-ASCII Character Handling**: Newtonsoft.Json has better support for handling non-ASCII characters and encoding issues, which is essential for internationalization and localization (this project is designed to be used with french documents).

## Astah UML 10
We chose [Astah UML](https://astah.net/products/astah-uml/) for all our UML diagrams because it is a tool that can produce high-quality UML diagrams in a really short time and in a uniform way (things described in a class diagram can be reused in a sequence diagram, etc.). We can safely assume that maintainers of this project are already used to using this program, which saves them a considerable amount of time.

We can also freely choose the placement of elements (to demonstrate, for example, the application's layers).

But, unlike document as code like PlantUml or mermaid, this requires tracking changes on Git in binary form (which is not practical). To resolve this, each feature has it's own astah file, and we can simpliy move the information to the master UML.astah file after the feature is merged. If features need to change a dependency, the developer will have to update the master UML file in develop branch and merge it back to the feature branch.

- [Some good uses cases are discussed here (why planuml fails in certain situations)](https://news.ycombinator.com/item?id=26980704)
- [The pros and cons of diagram-as-code for software architecture](https://icepanel.io/blog/2025-02-05-the-pros-and-cons-of-diagram-as-code-for-software-architecture)