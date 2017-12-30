[[Home]] >> [[Settings|Home#settings--]] >> Execute on startup

# Execute on startup

Lets execute shell commands on startup.

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            "npm install",
            
            {
                "command": "composer install",
                "name": "My composer command"
            }
        ]
    }
}
```

## Possible values

### String (shell command)

The command to execute. Strings support [[placeholders|values]].

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            "npm install",
            "npm install --save ${myRequiredNodeModule}"
        ],

        "values": {
            "myRequiredNodeModule": "node-simple-socket"
        }
    }
}
```

### Object (settings)

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " !require('fs').existsSync( $v['workspaceroot'] + '/node_modules' ) "
            },

            {
                "command": "composer require ${myRequiredComposerPackage}",
                "name": "Install Composer pachage '${myRequiredComposerPackage}'"
            }
        ],

        "values": {
            "myRequiredComposerPackage": "psr/log"
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `command`<sup>*</sup> | The shell command to execute. |
| `cwd`<sup>*</sup> | The custom working directory for the execution to use. Relative paths will be mapped to the root directory of the current workspace. |
| `if` | [[(JavaScript) Code\|if]], which checks if command should be executed or not. |
| `ignoreIfFail` | Continue if execution fails or not. Default: `(false)` |
| `name`<sup>*</sup> | The custom (display) name. |
| `noPlaceHolders` | Do not use [[placeholders\|values]] in `command` property. Default: `(false)` |

<sup>* supports [[placeholders|values]]</sup>
