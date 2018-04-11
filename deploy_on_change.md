[[Home]] >> [[Packages|Home#packages-]] >> Deploy on change

# Deploy on change

Deploys a file automatically when it is changed by user or something else like a background service.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": true,

                "files": [
                    "**/*.css",
                    "**/*.js"
                ],

                "targets": [ "My test target" ]
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

## Possible values

### As boolean value

The following example deploys any file of the package, by using its target list (`My test target`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": true,

                "files": [
                    "**/*.css",
                    "**/*.js"
                ],

                "targets": [ "My test target" ]
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

### As array / target list

Deploys any file of the package, by using an own target list (`My local FTP server`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": [ "My local FTP server" ],

                "files": [
                    "**/*.css",
                    "**/*.js"
                ]
            }
        ],

        "targets": [        
            {
                "name": "My local FTP server",
                "type": "ftp"
            }
        ]
    }
}
```

### As object / file filter

Deploys the files of the package, by using [minimatch](https://github.com/isaacs/minimatch) sub filters (`**/*.min.css` and `**/*.min.js`), to `My ZIP target`.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": {
                    "files": [
                        "**/*.min.css",
                        "**/*.min.js"
                    ],

                    "targets": [ "My ZIP target" ]
                },

                "files": [
                    "**/*.css",
                    "**/*.js"
                ],

                "targets": [ "My 2nd ZIP target" ]
            }
        ],

        "targets": [        
            {
                "name": "My ZIP target",
                "type": "zip"
            },

            {
                "name": "My 2nd ZIP target",
                "type": "zip"
            }
        ]
    }
}
```

If you do not define a target list in `deployOnChange`, the list of targets from package is used (here: `My 2nd ZIP target`).

## Buttons

You can setup a (global) button, which can activate or deactivate the feature:

```json
{
    "deploy.reloaded": {
        "deployOnChangeButton": true
    }
}
```

### Possible values

#### As boolean value

Indicates if a button should be shown or not.

```json
{
    "deploy.reloaded": {
        "deployOnChangeButton": true
    }
}
```

#### As object

Settings for a button.

```json
{
    "deploy.reloaded": {
        "deployOnChangeButton": {
            "text": "Change deploy on change state.",
            "tooltip": "Click here to change state",
            "color": "#fff"
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `color` | The custom (text) color. |
| `enabled` | Enable button or not. Default: `(true)` |
| `isRight` | Put button on the right side or not. Default: `(false)` |
| `priority` | The priority. |
| `text`<sup>*</sup> | The custom display text. |
| `tooltip`<sup>*</sup> | The custom tooltip text. |

<sup>* supports [[placeholders|values]]</sup>
