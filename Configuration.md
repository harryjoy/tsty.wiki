Tsty configuration is completely configurable/replaceable by adding ConfigurationBuilder to Application. You can register new configuration builder as follow:

```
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
