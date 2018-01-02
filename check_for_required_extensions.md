[[Home]] >> [[Settings|Home#settings--]] >> Check for required extensions

# Check for required extensions

Checks for required and/or recommended [Visual Studio Code extensions](https://marketplace.visualstudio.com/vscode) on startup.

```json
{
    "deploy.reloaded": {
        "requiredExtensions": {
            "mkloubert.vscode-git-notify": null,

            "eamodio.gitlens": true,

            "mkloubert.vs-media-player": {
                "isMustHave": false
            }
        }
    }
}
```

## Possible Values

### (null)

Shows a warning message, when the extension has not been found.

```json
{
    "deploy.reloaded": {
        "requiredExtensions": {
            "mkloubert.vscode-git-notify": null
        }
    }
}
```

### Bool

Show an error message `(true)` and skip loading the configuration, when extension has not been found, or show a warning message instead `(false)`.

```json
{
    "deploy.reloaded": {
        "requiredExtensions": {
            "eamodio.gitlens": true,

            "mkloubert.vs-media-player": false
        }
    }
}
```

### Object (settings)

```json
{
    "deploy.reloaded": {
        "requiredExtensions": {
            "eamodio.gitlens": {
                "isMustHave": true,

                "if": " 'mkloubert' === require('os').userInfo().username "
            },

            "mkloubert.vs-media-player": {
                "isMustHave": false,
                
                "platforms": [ "win32" ]
            }
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `if` | One or more [[conditions\|if]] (as JavaScript code) that defines if entry is available or not. |
| `isMustHave` | Show an error message `(true)` and skip loading the configuration, when extension has not been found, or show a warning message instead `(false)`. Default: `(false)` |
| `platforms` | One or more platform names the entry is for, s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) |
