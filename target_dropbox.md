[[Home]] >> [[Targets|Home#targets-]] >> dropbox

# DropBox

Uploads files to a [DropBox](https://www.dropbox.com) folder.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "dropbox",
                "name": "My DropBox folder",
                "description": "Deploy to my DropBox folder",

                "dir": "/sub/directory/inside/the/folder",
                "token": "<ACCESS-TOKEN>"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir`<sup>*</sup> | The target directory inside the folder. Default: `/` |
| `token`<sup>*</sup> | The generated access token from [App Console](https://www.dropbox.com/developers/apps). |

<sup>* supports [[placeholders|values]]</sup>
