[[Home]] >> [[Targets|Home#targets-]] >> local

# Local or shared network folders inside a LAN

Deploys to a local folder or a shared folder (like SMB) inside your LAN.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "local",
                "name": "My local folder",
                "description": "A local folder",

                "dir": "E:/test/my_package_files"
            },

            {
                "type": "local",
                "name": "My network folder",
                "description": "A SMB shared network folder",

                "dir": "\\\\MyServer\\my_package_files"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir`<sup>*</sup> | The target directory. Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or the `.vscode` folder. Default: `./out` |
| `empty` | Empty target directory BEFORE deploy or not. Default: `(false)` |
| `syncTime` | Try to synchronize the timestamps between source and target files or not. Default: `(true)` |

<sup>* supports [[placeholders|values]]</sup>
