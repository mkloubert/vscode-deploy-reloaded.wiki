[[Home]] >> [[Packages|Home#packages-]] >> Deploy on save

# Deploy on save

Defines if files should be automatically deploy, when the user saves them in editor.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnSave": true,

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
