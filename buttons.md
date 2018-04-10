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
