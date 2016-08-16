tsty
===================
Configurable and modular Node backend framework built in TypeScript.

You should read "tsty" as "Tasty". (You know, Just for FUN!)

## Application Startup Process
`serve` method of `App.application` object is used to start the application. Following operations are executed when `serve` method is called:

- Check if the application is already running, if yes then return otherwise move forward.
- Build application configuration by going through all registered config builders.
- Connect to the database. (by default MongoDB)
- Start server engine. (by default ExpressJS)
- Run all registered application initializers.

Other than this, a default application initializer is added to load modules of the application. Name of this initializer is `ModuleInitializer` and it does following operations:

- Wait for server engine to start and register `app` module to the system. Once `app` module is resolved do further processing.
- Get the list of disabled modules and paths, from which modules needs to be loaded, from application configuration. Check and add `node_modules` in the list of paths for modules.
- Loop over module paths and execute following for each path:
  - Get all directories under the path.
  - Loop through all directories and check if they contains `packageJson` file as configured in the application configuration.
  - If the file is not found then go to next directory and if the file exists then process further.
  - Look for `moduleNameInPackageJson` field in the file, if does not exists then go to next directory and if found then that means current folder represents a module for the application.
  - Get the module name, version and dependencies from file and registers new module with provided information into the application and go to next directory.

## Exported fields, methods, classes and interfaces:
Following are list exported items:

Name | description
--- | ---
configBuilder | `ConfigBuilder` instance which can be used to register new configuration builder for the application.
initializer | `AppInitializer` instance which can be used to add new application initializer.
application | Main `Application` instance.
ExpressManager | ExpressJS configuration manager.
MongoDecorators | Mongoose decorators.
Module | Module definition. It can be used to create new module for the application.
Events | Events definition. It can be used to create new events implementation for the application.
StaticLogger | A Static Logger that provides `info`, `debug` and `error` static methods to log different messages.
Database | Application database definition, extend this class to implement your own database engine.
Server | Application server definition, extend this to override default express server functionality.
MongoDB | MongoDB implementation, extend this to override default functionality.
DatabaseFactory | Database factory, to which new database engines can be registered.
ServerFactory | Factory for the server to which new server engine implementations can be registered.
Configuration | Type of application configuration.
IAppInitializer | Application initializer interface, implement this for defining your own application initializer.
IDbModel | Database model interface, extend this to add more details to your database model.
MongoModel | MongoDB model interface.
IConfigBuilder | Configuration builder interface, implement this to create new configuration builder class.
IServerEngine | Server engine interface, implement this to define custom server engine implementation.
IExpressConfig | Express configuration interface, implement this to define new express configuration manager.

## Links
- [HTTP Framework](https://github.com/harryjoy/tsty/wiki/API-%5C-HTTP-engine)
- [Database](https://github.com/harryjoy/tsty/wiki/Database-engine)
- [Configuration](https://github.com/harryjoy/tsty/wiki/Configuration)
- [Application Initializers](https://github.com/harryjoy/tsty/wiki/Application-Initializer)
- [Mongoose Decorators](https://github.com/harryjoy/tsty/wiki/Mongoose-decorators)
