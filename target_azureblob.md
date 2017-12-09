[[Home]] >> [[Targets|Home#targets-]] >> azureblob

# Azure blob storages

Deploys to a container of an Azure blob storage.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "azureblob",
                "name": "My Azure blob storage",
                "description": "A container in an Azure blob storage",

                "container": "my-container",
                "account": "my-storage-account",
                "accessKey": "<ACCESS-KEY-FROM-AZURE-PORTAL>"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `accessKey`<sup>*</sup> | The access key from the [Azure portal](https://portal.azure.com). |
| `account`<sup>*</sup> | The name of the storage account. |
| `container`<sup>*</sup> | The name of the container to deploy to. Default: `vscode-deploy-reloaded` |
| `dir`<sup>*</sup> | The directory inside the container where to deploy to. Default: `/` |
| `hashContent` | Hash content or not. Default: `(false)` |
| `host`<sup>*</sup> | The custom hostname to use. |
| `useDevelopmentStorage` | Use local development storage or not. Default: `(false)` |

<sup>* supports [[placeholders|values]]</sup>
