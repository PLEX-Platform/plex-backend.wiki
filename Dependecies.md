# Dependecies PLEX backend

**net5.0**: The framework that the application targets

**Automapper 11.0.0**: Used to simplify converting objects, primary use to convert database objects to API resources

**Microsoft Entity FrameworkCore 5.0.13**: Object-relation mapper that eliminates the need for most of the data-access code that typically needs to be written. On top of the base EFCore package the following packages are also used:
 - Design
 - SqlServer
 - Tools
 - Relational

**Swashbuckle AspNetCore 6.2.3**: Used for creating a swagger homepage when running the application in development, provides a easy to use UI to test API calls

**Bogus 34.0.1:** Library used to create fake data for seeding the database during development

**Microsoft NET Test Sdk 16.9.4**: Required for building .NET test projects

**XUnit 2.4.1**: The testing library used for the application

**Coverlet 3.0.2**: Library used to create testcoverage reports
