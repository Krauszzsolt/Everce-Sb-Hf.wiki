**[note: this documentation was assigned to our fifth member, who left us during the last weekend without completing his tasks]**

## Structure
The server-side is made up of 3 layers: data access layer, business logic layer and service layer.

The **data access layer** provides the entities and the database context for the rest fo the layers. Database access is managed through here. For ORM, we chose Entity Framework Core, the standard for .NET Core applications. It supports many different database servers and security protocols.

The **business logic layer** responds to requests from the API layer. It is made up of services, which are used via interfaces by the service layer. The services are provided to the service layer using dependency injection. File management is also located here. The AuthenticationService handles registration, authentication and token generation.

The **service layer** provides an API accesible via HTTP requests. It is made up of controllers and methods, which provide the various services to the clientside. Every interface action can be matched to a method on one of the controllers. This layer simply forwards data to and from the business logic layer and restricts access to the various endpoints.

## API security
The service layer manages access to the various interface methods. Each HTTP request for a restricted API endpoint must arrive with an Authorizatzion header with a valid [JWT token](https://jwt.io/). Furthermore, the user needs to be in the correct role (e.g. Administrator for the admin-restricted endpoints) to access the endpoint. If the request fails to meet either of these conditions, it is rejected with HTTP code 401 (Unauthorized).

The JWT tokens checked by a [middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-3.1) and an authorization [attribute](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes/). This attribute can decorate a method or a controller. An API endpoint can only be accessed, if the requesting party has a valid token.

## User management
User management and role management is done via the [ASP.NET Core Identity](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-3.1&tabs=visual-studio) API. This API is the standard in ASP.NET applications and provides many basic functionalities needed for user management (e.g. password hashing), which speeds up development greatly.

## Notes
Currently, the secret used for generating the JWT tokens and the basic admin account credentials are not encrypted. There are several methods to provide this data securely (central password stores, encrypted configuration files, etc.), but it ultimately depends on where the system is installed and what is the level of security needed. So we considered this out-of-scope for the assignment.

The files are not checked against any kind of antivirus software, as this would require integrating one into the system. This, again, depends on specific circumstances, so we considered this out-of-scope as well.