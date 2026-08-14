# Application
- Class Library
- Contains the use cases for your application.

# Reference
- Need the reference to the Domain project to access the domain entities and business logic.

# Packages
- Using MediatR here.
	- We can choose not to use Mediatr and implement our own use case handlers, but Mediatr is a good choice for this project.
- Installing FluentValidation.DependencyInjection package to register all validators in the assembly.
