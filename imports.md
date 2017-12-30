[[Home]] >> [[Settings|Home#settings--]] >> Imports

# Imports

Defines one or more setting files to import.

Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or your `.vscode` folder.

```json
{
    "deploy": {
        "imports": [
            "./myDeploySettings.json",

            {
                "from": "\\\\MyCompany\\MyProject\\teamSettngs.json"
            }
        ]
    }
}
```

## Possible values

### String (source)

```json
{
    "deploy": {
        "imports": [
            "./myDeploySettings.json"
        ]
    }
}
```

### Object (settings)

```json
{
    "deploy": {
        "imports": [
            {
                "from": "\\\\MyCompany\\MyProject\\teamSettngs.json",
                "if": " 'kloubert_pc' !== $v['hostname'] "
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `from` | The source (file) with the settings to import. Relative paths will be mapped to the current user's [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded`) or settings (`.vscode`) folder. |
| `if` | [[(JavaScript) Code\|if]], which checks if import entry should be used or not. |
| `platforms` | One or more platform names the entry is for. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform)
