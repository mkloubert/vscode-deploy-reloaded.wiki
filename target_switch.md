[[Home]] >> [[Targets|Home#targets-]] >> switch

# Switch

Switches between existing [targets](home#targets-).

You can change the state of a switch by using the `Deploy Reloaded: Switches` (`extension.deploy.reloaded.switches`) command or a [button](#button).

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "name": "My SFTP switch",
                "type": "switch",

                "options": [
                    {
                        "name": "Server 1",
                        "targets": [ "sftp1" ],

                        "isDefault": true
                    },

                    {
                        "name": "Server 2",
                        "targets": [ "sftp2" ]
                    }
                ]
            },

            {
                "name": "sftp1",
                "type": "sftp",
                
                // ...
            },
            {
                "name": "sftp2",
                "type": "sftp",
                
                // ...
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `button` | Displays a [button](#button) in the status bar. Can also be a boolean value to indicate if a button should be displayed or not. Default: `(true)` |
| `options` | One or more [option](#options). Can also be one or more string which the [targets](home#targets-) to deploy to (relative and local paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or the `.vscode` folder inside the underlying workspace (s. [external sources](external_sources)). |

## Button

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "name": "My SFTP switch",
                "type": "switch",

                "button": {
                    "color": "#ffff00",
                    "text": "${switch}: ${switchOption}",
                    "tooltip": "Click here to change the current option of that switch..."
                }

                // ...
            },

            // ...
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `color`<sup>*</sup> | The custom text color. Default: `#ffffff` |
| `enabled` | Enable button or not. Default: `(true)` |
| `isRight` | Put button on the right side or not. Default: `(false)` |
| `priority` | The priority. |
| `text`<sup>*</sup> | The custom text. |
| `tooltip`<sup>*</sup> | The custom tooltip. |

<sup>* supports [[placeholders|values]]</sup>

### Additional [[placeholders|values]]

| Name | Description |
| ---- | --------- |
| `switch` | The name of the current switch. |
| `switchOption` | The name of the selected switch option. |

## Options

| Name | Description |
| ---- | --------- |
| `description` | The description. |
| `isDefault` | Is default option or not. Default: `(false)` |
| `name` | The (display) name. |
| `targets` | One or more [target](home#targets-) (names) to deploy to. |
