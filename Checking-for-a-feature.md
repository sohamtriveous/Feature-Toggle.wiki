####Checking for a feature

You can check for a feature using the check method
```java
Toggle.with(context).check("custom_network_component").start(new cc.soham.toggle.callbacks.Callback() {
            @Override
            public void onStatusChecked(CheckResponse checkResponse) {
                updateUiAfterResponse(checkResponse.featureName, checkResponse.state, checkResponse.featureMetaData, checkResponse.ruleMetadata, checkResponse.cached);
            }
        });
```

You can also set a default value in case the config was never checked before
```java
Toggle.with(context).check("custom_network_component").defaultState(Toggle.ENABLED).start(new cc.soham.toggle.callbacks.Callback() {
            @Override
            public void onStatusChecked(CheckResponse checkResponse) {
                updateUiAfterResponse(checkResponse.featureName, checkResponse.state, checkResponse.featureMetaData, checkResponse.ruleMetadata, checkResponse.cached);
            }
        });
```

In case you used a URL in setConfig, you can also use the getLatest flag to get the latest config before making the callback
```java
Toggle.with(context).check("custom_network_component").getLatest().defaultState(Toggle.ENABLED).start(new cc.soham.toggle.callbacks.Callback() {
            @Override
            public void onStatusChecked(CheckResponse checkResponse) {
                updateUiAfterResponse(checkResponse.featureName, checkResponse.state, checkResponse.featureMetaData, checkResponse.ruleMetadata, checkResponse.cached);
            }
        });
```

In case a default state was not mentioned in the request and a configuration was not downloaded, the default state of the feature would be Toggle.DEFAULT_STATE.

###Optional params when using check

- onError(ErrorCallback errorCallback): provide an optional callback in case any error is encountered in checking the state of the feature
- getLatest(): checks for the latest Config before returning the state (only valid for URL powered configs)
- defaultState(String defaultState): sets the default state of this request

For more information do check the [implementation of CheckRequest.Builder](https://github.com/triveous/Feature-Toggle/blob/master/toggle/src/main/java/cc/soham/toggle/CheckRequest.java)

####How to interpret a response to a check?

The response to a request to check a feature is a CheckResponse object, which contains the following fields:
- **"featureName"**: the name of the feature that is being checked
- **"state"**: the state of the feature post check, apart from Toggle.ENABLED, Toggle.DISABLED, Toggle.DEFAULT_STATE, this can be any string. You can have 10, 20 or a 1000 states, it is completely up to you, the state that you include in your config will be reflected here.
- **"featureMetadata"**: the optional feature metadata that was included in the config
- **"ruleMetadata"**: the optional rule metadata that was included in the config, this will be taken from the exact rule that was matched to arrive at the current state of the feature. If no rule was matched to arrive at the resultant state (or the metadata in that rule is absent), this field will be null.
- **"cached"**: a boolean that represents whether the resultant state is a result of a cache lookup (or a live config lookup)

For most cases, you would just need to look at the "state" variable to understand the state of a feature.

####Feature and Rule metadata

We have included specific fields like feature and rule metadata in the config to be able to share more information about the feature apart from the state itself. 
- For example, when you check for a new feature like "video", you might want to show a small snack/toast to the user describing the feature. You can store that message in the feature metadata field.
- You might want to do some additional custom checks after a given feature's state has been checked, so after checking if the "video" feature is enabled or not, you might want to set options for the size of the video view. In that case, you can store a json (or any other format) in the metadata field and then parse it yourself to enable your custom logic.
- You might want to disable the "video" feature on a certain device and when you do, you might want to show a custom error message, so you can put metadata on a rule, thereby giving you the ability to store the error message in the rule itself so you can display that on relevant devices.