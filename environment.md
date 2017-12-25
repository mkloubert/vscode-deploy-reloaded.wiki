[[Home]] >> [[Settings|Home#settings--]] >> Environment settings

# Environment settings

Defines settings for the environment of the current process.

```json
{
    "deploy.reloaded": {
        "env": {
            "importVarsAsPlaceholders": true,

            "vars": {
                "ANDROID_HOME": "${homeDir}/android/sdk",
                "Path": "E:\\ant\\bin;${Path}"
            }
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `importVarsAsPlaceholders` | Automatically import environment variables as [[placeholders\|values]] or not. Default: `(true)` |
| `vars`<sup>*</sup> | Defines one or more additional [environment variable](#variables) for the current process. |

<sup>* supports [[placeholders|values]]</sup>

## Variables

Defines one or more environment variable for the current process.

```json
{
    "deploy": {
        "env": {
            "vars": {
                "JAVA_HOME": "C:\\Program Files\\Java\\jdk1.8.0_51"
            }
        }
    }
}
```
