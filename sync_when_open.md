[[Home]] >> [[Packages|Home#packages-]] >> Sync when open

# Sync when open

This feature synchronizes files from a remote [target](home#targets--) when opening in the editor automatically.

This happens:

* when the file can be downloaded from remote
* the remote file is newer
* the local file has NOT been changed while the current editor session

## Settings

### As object

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": true,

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

| Name | Description |
| ---- | --------- |
| `exclude` | Files to exclude (s. [node-glob](https://github.com/isaacs/node-glob)). |
| `files` | Files to include (s. [node-glob](https://github.com/isaacs/node-glob)). Default: `**` |

### As string (target name)

You can define the name of the [target](home#targets--), that is used to sync files from.

In that case the [patterns](https://github.com/isaacs/node-glob) of the underlying [package](home#packages--) are used.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": "My test target"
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

### As boolean value

You can define if the feature is activated for all files of the underlying [package](home#packages--) or not.

In that case the [target list](https://github.com/isaacs/node-glob) (`targets`) of the underlying package is used.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": true,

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
