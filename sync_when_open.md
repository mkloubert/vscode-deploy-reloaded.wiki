[[Home]] >> [[Packages|Home#packages-]] >> Sync when open

# Sync when open

This feature synchronizes files from a remote [target](home#targets--) when opening in the editor automatically.

![Demo Sync when open](https://raw.githubusercontent.com/mkloubert/vscode-deploy-reloaded/master/img/demo2.gif)

This happens:

* when the file can be downloaded from remote
* the remote file is newer
* the local file has NOT been changed while the current editor session

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": true,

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

The following example syncs any file of the package, by using its target list (`My test target`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": true,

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

### As string / target

Syncs any file of the package, by using a custom target (`My local FTP server`).

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": "My local FTP server",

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

Syncs the files of the package, by using [minimatch](https://github.com/isaacs/minimatch) sub filters (`**/*.min.css` and `**/*.min.js`), from `My ZIP target`.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": {
                    "files": [
                        "**/*.min.css",
                        "**/*.min.js"
                    ]
                },

                "files": [
                    "**/*.css",
                    "**/*.js"
                ],

                "targets": [ "My ZIP target" ]
            }
        ],

        "targets": [        
            {
                "name": "My ZIP target",
                "type": "zip"
            }        
        ]
    }
}
```
