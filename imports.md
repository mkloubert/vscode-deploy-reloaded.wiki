[[Home]] >> [[Settings|Home#settings--]] >> Imports

# Imports

Defines one or more setting files to import.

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

| Name | Description |
| ---- | --------- |
| `from` | The source (file) with the settings to import. Relative paths will be mapped to the current user's [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded`) or settings (`.vscode`) folder. |
| `if` | One or more conditions (as JavaScript code) that defines if entry is available or not, similar to  [[values\|values#code-]]. |
| `platforms` | One or more platform names the entry is for. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform)
