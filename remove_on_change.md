[[Home]] >> [[Packages|Home#packages-]] >> Remove on change

# Remove on change

Defines if files should be automatically removed on remote, when they are deleted inside the workspace.

![Demo Auto remove on remote](https://raw.githubusercontent.com/mkloubert/vscode-deploy-reloaded/master/img/demo5.gif)

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "removeOnChange": true,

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

The following example removes any file of the package, by using its target list (`My test target`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "removeOnChange": true,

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

Removes any file of the package, by using an own target list (`My local FTP server`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "removeOnChange": [ "My local FTP server" ],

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

Removes the files of the package, by using [minimatch](https://github.com/isaacs/minimatch) sub filters (`**/*.min.css` and `**/*.min.js`), in `My ZIP target`.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "removeOnChange": {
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

If you do not define a target list in `removeOnChange`, the list of targets from package is used (here: `My 2nd ZIP target`).

## Buttons

You can setup a (global) button, which can activate or deactivate the feature:

```json
{
    "deploy.reloaded": {
        "removeOnChangeButton": true
    }
}
```

### Possible values

#### As boolean value

Indicates if a button should be shown or not.

```json
{
    "deploy.reloaded": {
        "removeOnChangeButton": true
    }
}
```

#### As object

Settings for a button.

```json
{
    "deploy.reloaded": {
        "removeOnChangeButton": {
            "text": "Change remove on change state.",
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
