HTTP engine for Tsty is completely configurable/replaceable. Tsty by default comes with ExpressJS implementation but it is completely replaceable by any other http framework implementation of your choice.

Following are steps to implement http engine/service for other framework:

1. Implement `App.IServerEngine` interface.
2. Implement methods from IServerEngine in your class.
3. Register your implementation to `App.ServerFactory` with a unique name.
4. Update `configuration.serverEngine` with your implementation name.

# IServerEngine

## Properties
Only one property is exposed from this interface and that is `name`, which is intended to hold name for your implementation.

## Methods
### destroy
```typescript
destroy();
```
Destroy server engine instance. Clear all API routes and stop listening to any http(s) ports.

### start
```typescript
start(application: Application, database: App.Database);
```
Start server engine. Start http(s) framework and configure default routes.

### afterStartup
```typescript
afterStartup(cb?: Function);
```
Executed after `start` is completed, allows other implementator to do some after startup work.

# Configuration
`serverEngine` is used to determine which server engine implementation will be used for the application and following are http(s) configuration for the same:

```javascript
"http": {
    "port": 9000
}

"https": {
    "port": 443,
    "key": "",
    "ca": "",
    "cert": ""
}
```