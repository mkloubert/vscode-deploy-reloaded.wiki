[[Home]] >> [[Targets|Home#targets-]] >> zip

# ZIP files

Deploys to a ZIP file.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "zip",
                "name": "My ZIP file",
                "description": "Create a ZIP file in a target directory",

                "open": false,
                "dir": "E:/test"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir`<sup>*</sup> | The target directory of the new ZIP file. Relative paths will be mapped to the root directory of the underlying workspace. Default: `./out` |
| `fileName`<sup>*</sup> | The custom filename to use. Otherwise an automatic filename is generated. |
| `open` | Open file after is been created or not. Default: `(true)` |

<sup>* supports [[placeholders|values]]</sup>
