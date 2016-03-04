## Elements in a typical configuration

- a name (MANDATORY)
- a features section which in turn contains:
   - different features, each with
        - an optional default state: "default" that will be set in case no rules are matched or there is no "state" in the feature (OPTIONAL)
        - an optional override state: "state" that will be set as an override without matching any rules (OPTIONAL)
        - an optional rules section with multiple rules, they will be processed linearly and once a match happens in any rule, the state in that particular rule will be applied, so basically each rule has the following sections:
            - a "state" parameter: determines the state in case the rule is matched (MANDATORY)
            - an "apilevel_min" paramter: the minimum api level that will match this rule (OPTIONAL)
            - an "apilevel_max" parameter: the maxiumum api level that will match this rule (OPTIONAL)
            - an "appversion_min" parameter: the minimum app version that will match this rule (OPTIONAL)
            - an "appversion_max" parameter: the maximum api level that will match this rule (OPTIONAL)
            - a "date_min" parameter: the minimum date (in epoch time) that will match this rule (OPTIONAL)
            - a "date_max" parameter: the maximum date (in epoch time) that will match this rule (OPTIONAL)
            - a "buildtype" parameter: the build tupe that will match this rule (OPTIONAL)
            - a "device" parameter: contains a list of devices, each containing a "manufacturer" and/or "model", matching any device will again (OPTIONAL)
        - a rule will need to contain a state (that will be applied in case the rule is matched) and at least one of the other parameter
        - in case there are multiple devices in a rule, any one device needs to be matched for the device parameter to be matched (OR)
        - in case there are multiple parameters in a rule, they all need to be matched for the rule to be matched (AND)
        - in case there are multiple rules in a feature and the first rule matched (traversed in a linear manner) will be applied to the state, in that case no further rules will be processed
        - in case there are multiple rules in a feature and no rules are matched, the default state in the rule (explicitly mentioned) or the "default" state in case no default state was passed in the request 

## A sample configuration
```javascript
{"name": "myapp", "features":
    [
        {"name":"video", "default": "enabled", "rules":[
            {"state": "disabled", "value": 
                {"apilevel_min": 21, "apilevel_max": 23, "appversion_min": 11, "appversion_max": 13, "date_min": 1452766668000, "date_max": 1455566668000, "device":[{"manufacturer":"xiaomi","model":"mi3"}, {"manufacturer":"samsung", "model":"s4"}]}
        }, 
            {"state": "disabled", "value": {"appversion_max": 13}}
        ]}
    ]
}
```

Here the configuration has
- one feature called video, which is enabled by default, this feature has two rules
   - the first rule check for a combination (and) of min and max api level, app versions, dates and devices
   - the second rule checks for a max api version and then disables the state