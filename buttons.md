[[Home]] >> [[Settings|Home#settings--]] >> Buttons

# Buttons

Defines one or more global buttons, which execute an editor command.

The following example defines a button, which executes the command `extension.deploy.reloaded.pullPackgeFiles` with the arguments `My PHP files` (package name) and `My FTP server` (target name).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My PHP files",
                
                "files": [
                    "**/*.php"
                ]
            }
        ],
        
        "targets": [
            {
                "type": "ftp",
                "name": "My FTP server"
            }
        ],

        "buttons": [
            {
                "text": "Pull PHP files from FTP",
                
                "command": "extension.deploy.reloaded.pullPackgeFiles",
                "arguments": [ "My package", "My FTP server" ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `arguments` | One or more arguments for the underlying command of that button. |
| `color` | The custom (text) color. |
| `command` | The custom ID of the underlying command to execute. |
| `enabled` | Enable button or not. Default: `(true)` |
| `isRight` | Put button on the right side or not. Default: `(false)` |
| `priority` | The priority. |
| `text`<sup>*</sup> | The custom display text. |
| `tooltip`<sup>*</sup> | The custom tooltip text. |

<sup>* supports [[placeholders|values]]</sup>
