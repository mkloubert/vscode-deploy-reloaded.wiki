[[Home]] >> [[Settings|Home#settings--]] >> Check for requirements

# Check for requirements

Defines one or more (JavaScript) code, which check for required things.

```json
{
    "deploy.reloaded": {
        "checkForRequirements": [
            " 'my_host' === require('os').hostname() ",

            {
                "name": "Check for Linux",
                "condition": " 'linux' === process.platform ",
                "isMustHave": true
            }
        ]
    }
}
```

## Possible Values

### String (code)

Show an error message `(true)` and skip loading the configuration, when extension has not been found, or show a warning message instead `(false)`.

```json
{
    "deploy.reloaded": {
        "checkForRequirements": [
            " 'my_host' === require('os').hostname() "
        ]
    }
}
```

### Object (settings)

```json
{
    "deploy.reloaded": {
        "checkForRequirements": [
            {
                "name": "Check for hostname",
                "condition": " 'my_host' === require('os').hostname() "
            },

            {
                "name": "Check for Linux",
                "condition": " 'linux' === process.platform ",
                "isMustHave": true
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `isMustHave` | Show an error message `(true)` and skip loading the configuration, if condition does not match, or show a warning message instead `(false)`. Default: `(false)` |
| `name` | The custom (display) name for the condition. |
| `platforms` | One or more platform names the entry is for, s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) |
