# Dependecies PLEX backend

**[.NET5.0](https://dotnet.microsoft.com/en-us/download/dotnet/5.0)**: The framework that the application targets

## Application dependecies

**[Automapper](https://automapper.org/) 11.0.0**: Used to simplify converting objects, primary use to convert database objects to API resources

**[Microsoft Entity FrameworkCore](https://docs.microsoft.com/en-us/ef/core/) 5.0.13**: Object-relation mapper that eliminates the need for most of the data-access code that typically needs to be written. On top of the base EFCore package the following packages are also used:
 - Design
 - SqlServer
 - Tools
 - Relational

**[Swashbuckle AspNetCore](https://docs.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-6.0&tabs=visual-studio) 6.2.3**: Used for creating a swagger homepage when running the application in development, provides a easy to use UI to test API calls

**[Bogus](https://github.com/bchavez/Bogus) 34.0.1:** Library used to create fake data for seeding the database during development

## Testing dependecies

**[Microsoft NET Test Sdk](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-test) 16.9.4**: Required for building .NET test projects

**[xUnit](https://xunit.net/) 2.4.1**: The testing library used for the application

**[Coverlet](https://github.com/coverlet-coverage/coverlet) 3.0.2**: Library used to create testcoverage reports
