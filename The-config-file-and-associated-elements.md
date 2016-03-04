## Elements in a typical configuration

- a **"name"** that denotes the name of this configuration file (MANDATORY)
- a features section which in turn contains:
   - different features, each with
        - a **"name"** field that denotes the name of this feature (MANDATORY)
        - an optional default state: **"default"** that will be set in case no rules are matched or there is no "state" in the feature (OPTIONAL)
        - override state: **"state"** that will be set as an override without matching any rules (OPTIONAL)
        - feature metadata: **"feature_metadata"** that can be used to communicate any feature details (OPTIONAL) 
        - an optional rules section with multiple rules, they will be processed linearly and once a match happens in any rule, the state in that particular rule will be applied, so basically each rule has the following sections:
            - **"state"**: determines the state in case the rule is matched (MANDATORY)
            - **"ruleMetadata"**: metadata for the given rule (MANDATORY)
            - **"apilevel_min"**: the minimum api level that will match this rule (OPTIONAL)
            - **"apilevel_max"**: the maxiumum api level that will match this rule (OPTIONAL)
            - **"appversion_min"**: the minimum app version that will match this rule (OPTIONAL)
            - **"appversion_max"**: the maximum api level that will match this rule (OPTIONAL)
            - **"date_min"**: the minimum date (in epoch time) that will match this rule (OPTIONAL)
            - **"date_max"**: the maximum date (in epoch time) that will match this rule (OPTIONAL)
            - **"buildtype"**: the build tupe that will match this rule (OPTIONAL)
            - **"device"**: contains a list of devices, each containing a "manufacturer" and/or "model", matching any device will again (OPTIONAL)

### Some notes
- a rule will need to contain a state (that will be applied in case the rule is matched) and at least one of the other parameter
- in case there are multiple devices in a rule, any one device needs to be matched for the device parameter to be matched (OR)
- in case there are multiple parameters in a rule, they all need to be matched for the rule to be matched (AND)
- in case there are multiple rules in a feature and the first rule matched (traversed in a linear manner) will be applied to the state, in that case no further rules will be processed
- in case there are multiple rules in a feature and no rules are matched, the default state in the rule (explicitly mentioned) or the "default" state in case no default state was passed in the request 

## A sample configuration
```javascript
{"name": "myapp", "features":
    [
        {"name":"video", "default": "enabled", "feature_metadata", "Welcome to the video feature", "rules":[
            {"state": "disabled", "ruleMetadata": "Error Message: Sorry this feature is disabled on this device", "value": 
                {"apilevel_min": 21, "apilevel_max": 23, "appversion_min": 11, "appversion_max": 13, "date_min": 1452766668000, "date_max": 1455566668000, "device":[{"manufacturer":"xiaomi","model":"mi3"}, {"manufacturer":"samsung", "model":"s4"}]}
        }, 
            {"state": "disabled", "value": {"appversion_max": 13}}
        ]}
    ]
}
```

Here the configuration has
- one feature called video and an associated metadata field which contains the message to be displayed when this feature is enabled (It is upto you how you use this metadata field), which is enabled by default and this feature has two rules
   - the first rule check for a combination (and) of min and max api level, app versions, dates and devices, this rule also has a metadata field that contains the error message the might be thrown in case this rule is matched (It is upto you how you use this metadata field)
   - the second rule checks for a max api version and then disables the state