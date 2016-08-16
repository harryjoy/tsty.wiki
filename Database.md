Database engine for Tsty is completely configurable/replaceable. Tsty by default comes with MongoDB implementation but that is completely replaceable by any other database implementation of your choice.

Following are steps to implement DB engine/service for other databases:

1. Implement a class that extends `App.Database`.
2. Implement all the abstract methods from `App.Database`.
3. Register your implementation with `App.DatabaseFactory` with a unique name.
4. Update `configuration.db` to have your implementation name as database engine name.
5. Implement `App.IDbModel` for your database model and use it in database implementation.

# `App.Database<T, U, Z>`
It is the abstract class that needs to be implemented by you for defining new database engine. It covers all generic functionality with following abstract methods to make all database implementation uniform. Generics parameter to the class are as follows:

- T: Database connection type. (for example `mongoose.connection` for MongoDB)
- U: Interface that extends `App.IDbModel`.
- Z: Database model type. (for example `mongoose.Model` for MongoDB)

## Abstract methods
All abstract methods of App.Database is explained below:

### connect
```typescript
abstract connect(): Promise<{}>;
```
This method is supposed to open a database connection with provided options.

### disconnect
```typescript
abstract disconnect(): Promise<{}>;
```
This method is supposed to disconnect any open database connection.

### isConnected
```typescript
abstract isConnected(): boolean;
```
This method should return true if any database connection is opened at the time.

### listem
```typescript
abstract listen(name: string, cb: Function): void | any;
```
To add generic connection listener, this method is supposed to attach passed `cb` callback to `name` event to currently open connection(s).

### updateModelStructure
```typescript
abstract updateModelStructure(model: MongoModel);
```
This method is used to process passed model structure and add any missing fields to model to make sure all required fields for further processing are available.

### bindModelListeners
```typescript
abstract bindModelListeners(modelData: MongoModel, listeners: Array<TListener>);
```
After model is created, bind any configured listeners to it.

### registerModel
```typescript
abstract registerModel(modelData: U): Array<Z>;
```
Register new mongo model; creates new database model and adds to an array. It should create database model for all open connections. It returns Array because model created for all opened connections needs to be returned in here.

## Common Methods
### constructor
```typescript
constructor(url: string, prefix: string, options?);
```
Creating new instance of this database engine. Parameters are as follows:
```
@param {string} url     Url for database.
@param {string} prefix  Prefix to be used while creating collections/tables for database.
@param {any} options Any other database options.
```

### reset
```typescript
reset(): void;
```
Reseting database engine. Closes database engine and clears out all models.

### registerModelPostSteps
```typescript
registerModelPostSteps(key: string, model: Z): void;
```
Performs some generic model registration post steps. Promisifies database model and adds to list. `key` is the name of model and `model` is the instance of new created model.

### isModelExistInModels
```typescript
isModelExistInModels(key: string): boolean
```
Check if model with specified name exists in list. Parameter `key` is the name of model to be checked. It returns `true` if model exists in list, otherwise `false`.

### getModel
```typescript
getModel(key: string): Z;
```
Get database model identified by key. Parameter `key` is the name of model to be returned.

## Properties
All 3 constructor parameters are protected properties of class so they can be accessed by an implementation. Other than this 2 other properties are available to implementation from `App.Database`:

1. `connection: T` --- current database connection reference
2. `models: { [key:string]: U }` --- map of registered model.

# Database configuration
Following are 2 the configuration for the database in Application.Config:

- db (string) --- identifier for database engine. This is used by `App.DatabaseFactory` to return required database implementation.
- dbOptions (object) --- contains database url, prefix and other database specific options. Again used by `App.DatabaseFactory` while creating new instance of identified database implementation.

# Default Implementation
MongoDB implementation is included by default in framework with following database properties:

```javascript
"url": "mongodb://localhost/tsty",
"prefix": "",
"options": {
   "debug": false
},
"dbs": []
```