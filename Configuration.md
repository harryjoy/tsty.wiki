Tsty comes with following default configuration:

Field | Type | Description
--- | --- | ---
name | String | Contains name of the framework. "Tsty"
secret | String | Secret to be used
framework | Object: `{ name: string, version: string }` | Contains framework information. This are populated based on "package.json" of Tsty.
http | Object: `{ port: number; }` | HTTP configuration. Default port is 9000.
https | Object: `{ port: number; key?: string; cert?: string; ca?: string; }` | HTTPS configuration.
serverEngine | String | Name of the server engine. Defaults to "express", if left blank or removed from list then "express" is used.
db | String | Name of the database engine. Defaults to "mongo", if left blank or removed from the list then "mongo" is used.
dbOptions | Object: `{url: string, prefix: string, options: { debug: boolean }, dbOption: Object, dbs: Array<string> }` | Database options to be used by database engine. Default database application trying to connect is "tsty" on "localhost".
url | Object: `{ modules: string, allModules: string; framework: string }` | Default URL mappings.
disabledModules | Array: [String] | List of disabled modules.
modulePaths | Array: [String] | Paths from which modules of application will be found. Defaults to "modules" and "node_modules" is also added to list while running the application.
packageJson | String | Name of file to look for module identity. Defaults to "package.json"
moduleNameInPackageJson | String | Which field to look for in packagaJson to mark it as a Tsty module. Defaults to "module"
moduleAppFileNameInPackageJson | String | Which field to look for in packageJson to identify main app file for the module. Defaults to "moduleAppFile".
moduleDependenciesInPackageJson | String | Which field to look for in packageJson to identify dependencies of the module. Defaults to "moduleDependencies"

Two ways to update default configuration:

1. Registering configuration builder.
2. Adding config.json file at root folder.

You can register new configuration builder as follow:

```typescript
import * as Promise from "bluebird";
import * as App from "./index"

class TestCB implements App.IConfigBuilder {
    configure(config: App.Configuration) {
        var defer = Promise.defer();
        // ... updating default configuration or adding new one
        defer.resolve();
        return defer.promise;
    }
};

App.configBuilder.addConfigBuilder(new TestCB());

```

Explanation:

Your class needs to implement `IConfigBuilder` interface which will force to have a `configure(config: App.Configuration)` method which has the current configuration as an argument which can be updated to add or modify the configuration.

You can add any number of configuration builder as you want. It will run all builders, one by one, at application startup.

Following are different ways to update or add new fields in configuration:
- You can update any default field listed above by directly accessing them from `config` object.
- `config` itself act as a map-like object so you can add any new key in it and retrieve it same way. For example: `config["me"] = "Harsh Raval";`
- `config` has 2 methods, namely `getExtra` and `putExtra` which can be used to add any extra configuration to it.

Another way to modify/add configuration is creating `config.json` file at root of your application or beside the main file of your application. ConfigurationBuilder implementation finds and picks up this file and overrides it on the default configuration.