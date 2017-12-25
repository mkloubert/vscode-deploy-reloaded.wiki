[[Home]] >> [[Packages|Home#packages-]] >> Remove on change

# Remove on change

Defines if files should be automatically removed on remote, when they are deleted inside the workspace.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "removeOnSave": true,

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
