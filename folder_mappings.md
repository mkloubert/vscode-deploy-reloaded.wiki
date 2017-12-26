[[Home]] >> [[Targets|Home#targets-]] >> Folder mappings

# Folder mappings

In the following example, all files inside `/dist` folder of the workspace will be deployed to `/my_package_files` of the FTP server instead of `/my_package_files/dist`.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp",

                "host": "ftp.example.com", "port": 21,
                "user": "mkloubert", "password": "P@assword123!",

                "dir": "/my_package_files",

                "mappings": {
                    "/dist/**/*": "/"
                }
            }
        ]
    }
}
```

You also can use an object with settings:

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                // ...

                "dir": "/my_package_files",

                "mappings": "mappings": {
                    "/dist/**/*": {
                        "to": "/"
                    }
                }
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `to`<sup>*</sup> | The directory on the target machine. |
