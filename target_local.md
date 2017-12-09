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
| `dir`<sup>*</sup> | The target directory. The scope for relative paths is the underlying workspace. Default: `./out` |
| `empty` | Empty target directory BEFORE deploy or not. Default: `(false)` |

<sup>* supports [[placeholders|values]]</sup>
