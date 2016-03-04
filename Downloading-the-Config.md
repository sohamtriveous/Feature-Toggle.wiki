### Downloading a config file

Before you can use Toggle, you would need to download or set the configuration file first, you can do that in the following ways

###### Let Toggle download the configuration file from a url

```java
Toggle.with(context).setConfig(myUrl);
```

Note: We also optionally use OkHttp (when available in the project dependency) to power setConfig(URL).

###### You can manually download the config yourself (as a String) and then pass the same to Toggle as a String (in the Config JSON format)
```java
String configInJson = ... // my custom code for downloading the config from my server and retrieving it as a json string
Toggle.with(context).setConfig(configInJson);
```
###### You can manually download the config yourself (as a Config object) and then pass the same to Toggle as a Config object
```java
Config config = ... // my custom call (say Retrofit for example) for retrieving the Config object from my server
Toggle.with(context).setConfig(config);
```

### Caching

Once setConfig is called (in any form) the config is then cached locally, so you can always check for a feature later, even if you are offline.

### Advantage of using setConfig on a URL

There is an advantage to using setConfig on a URL: at a later point, if you'd like to check for the latest state of a feature, you can use getLatest() to do just that:

```java
Toggle.with(context).check("video").getLatest().defaultState(Toggle.ENABLED).start(new cc.soham.toggle.callbacks.Callback() {
            @Override
            public void onStatusChecked(CheckResponse checkResponse) {
                handleFeatureResponse(checkResponse.featureName, checkResponse.state, checkResponse.featureMetaData, checkResponse.ruleMetadata, checkResponse.cached);
            }
        });
```
This will fetch the latest version of the config and then check for the state of the said feature.

Note: getLatest() will work only if you use setConfig on a URL. In case you have used manually setConfig on a String/Config object, we will be unable to get the latest configuration for obvious reasons.