[[Home]] >> [[Targets|Home#targets-]] >> app

# Apps or shell/batch scripts

Runs a shell command, that is used for deployment.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "app",
                "name": "My App target",

                "app": "myDeployScript.sh",

                "deployFlag": "--deploy",
                "pullFlag": "--pull",
                "deleteFlag": "--delete",

                "platforms": [ "linux", "darwin" ]
            },

            {
                "type": "app",
                "name": "My App target",

                "app": "myDeployScript.cmd",

                "deployFlag": "--deploy",
                "pullFlag": "--pull",
                "deleteFlag": "--delete",

                "platforms": [ "win32" ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `app`<sup>*</sup> | The (shell) command to execute. |
| `appendOperationFlag` | If `(true)`, the deploy operation argument will be append as last execution argument, but before the file list. Otherwise it will be submitted as first argument. Default: `(false)` |
| `arguments`<sup>*</sup> | List of one or more arguments for the invokation or the path to a [script](#argument-scripts) that provides them. |
| `asOneArgument` | Submit file list as one argument, separated by `fileSeparator`, or not. Default: `(false)` |
| `cwd`<sup>*</sup> | The custom working directory. |
| `deleteFlag` | The optional operation flag argument, that tells the command, that files should be deleted. |
| `deployFlag` | The optional operation flag argument, that tells the command, that files should be deployed / uploaded. |
| `dumpOutput` | Dump execution result to debug console (`CTRL + SHIFT + Y` or `CMD + SHIFT + Y`). Default: `(true)` |
| `fileSeparator`<sup>*</sup> | An expression that is used to concat a file list to one string. Default: `,` |
| `input`<sup>*</sup> | The value for `stdin`. |
| `inputEncoding`<sup>*</sup> | The encoding for `stdin` to use. |
| `inputIsScript` | If `(true)`: `input` is the path to a [script](#input-scripts) that provides the value for `stdin`. Default: `(false)` |
| `inputScriptOptions` | Options for the input script. |
| `outDirectory`<sup>*</sup> | The custom output directory. |
| `pathSeparator`<sup>*</sup> | A custom separator for the file paths. |
| `prependFileList` | If `(true)`, the list of files will be added as first arguments. Otherwise it will be submitted as last arguments. Default: `(false)` |
| `pullFlag` | The optional operation flag argument, that tells the command, that files should be pulled / downloaded. |
| `removeFoldersFlag` | The optional operation flag, that indicates if folders should be removed. |
| `runInTerminal` | Run in integrated terminal of the editor or not. Default: `(false)` |
| `submitFileList` | Submit file list or not. Default: `(true)` |
| `usePlaceholders` | Use [placeholder](values) for arguments or not. Default: `(false)` |
| `useRelativePaths` | Use relative file paths (if possible) or not. Default: `(false)` |

<sup>* supports [[placeholders|values]]</sup>

## Additional placeholders

The following, and additional predefined [[placeholders|values]], can also be used in arguments, if `usePlaceholders` is `(true)`:

| Name | Description |
| ---- | --------- |
| `cwd` | The working directory. |
| `filesToDeploy` | The list of files, separated by `fileSeparator` setting. |
| `operationFlag` | The value from `deleteFlag`, `deployFlag` or `pullFlag` setting. |
| `outDirectory` | The value from `outDirectory` setting. |
| `target` | The name of the target. |

## Argument scripts

A script must provide a public / exported `getArguments()` function:

```javascript
exports.getArguments = async function(args) {
    // return an array of arguments
};
```

`args` implements the [AppArgumentsScriptExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_plugins_app_.appargumentsscriptexecutionarguments.html) interface.

## Input scripts

A script must provide a public / exported `getInput()` function:

```javascript
exports.getInput = async function(args) {
    // you can return the value for 'stdin'
    // as string, Buffer or NodeJS stream
};
```

`args` implements the [AppInputScriptExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_plugins_app_.appinputscriptexecutionarguments.html) interface.
