An application initializer is a class whose `initialize` method will be executed after all basic application start activities, like database connection, configuration building and starting HTTP server, are finished. This allows you add your own startup handler to the application and do stuff there. There are bunch of activities which can be done in startup handler like adding default data in the database, checking the environment and based on it loading some files, etc.

Following are steps to register an application initializer:

1. Implement a class that implements `App.IAppInitializer`.
2. This will require your class to implement `initialize` method, which will be called on app startup.
3. Register or add your handler to the list of initializers for the application.

# AppInitializer
This is the class that lets to add new initializers for the application and call their initialize method on startup. Instance of this class is available as `App.initializer` to access in your implementation.

## Methods
### addInitializer
```typescript
addInitializer(handler: IAppInitializer): void;
```
Add new application initializer that will be executed when application is initiated.

### initialize
```typescript
initialize(app: Application): Promise<any>;
```
Walks through all application initializers and call their initialize method with the application as an optional argument. This method is meant for internal use only; do not call it on your own as it can result in unpredictable errors.

# IAppInitializer.intialize
```typescript
initialize<T>(app?: Application): Promise<T>;
```
Method that will be called when application initialization is about to complete.