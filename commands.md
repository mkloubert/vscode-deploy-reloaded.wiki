[[Home]] >> [[Settings|Home#settings--]] >> Commands

# Commands

Defines one or more commands that should be available in VS Code.

The following example will register the commands `mkloubert.mycommand` and `mkloubert.mycommand2`.

```json
{
    "deploy.reloaded": {
        "commands": {
            "mkloubert.mycommand": {
                "script": "./my-command-script.js",
                "options": {
                    "MK": 23979,
                    "TM": "5979"
                },

                "button": {
                    "text": "My command",
                    "tooltip": "An optional button for the command"
                }
            },

            "mkloubert.mycommand2": "E:/test/my-command-script2.js"
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `button` | Settings for optional [button](#button) in the status bar. |
| `cache` | Cache script or not. Default: `(false)` |
| `noFirstArgument` | Do not submit a [ScriptCommandExecutionContext](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_commands_.scriptcommandexecutioncontext.html) object as first argument. Default `(false)` |
| `options` | Optional data for the execution. |
| `script`<sup>*</sup> | The path of the script that is executed when command is invoked. If you use a relative path, the path will be mapped to an existing file inside the `.vscode` or current user`s [home directory](https://nodejs.org/api/os.html#os_os_homedir) \(`.vscode-deploy-reloaded` sub folder\). |
| `show`| Show button on startup or not. Default: `(true)` |

<sup>* supports [[placeholders|values]]</sup>

### button

| Name | Description |
| ---- | --------- |
| `color`<sup>*</sup> | The custom (text) color for the button. Default `#ffffff` |
| `enabled` | Enable button or not. Default `(true)` |
| `isRight` | Set button on the right side or not. Default `(false)` |
| `priority` | The custom priority. |
| `show` | Show button on startup or not. Default `(true)` |
| `text`<sup>*</sup> | The caption for the button. |
| `tooltip`<sup>*</sup> | The tooltip for the button. |

<sup>* supports [[placeholders|values]]</sup>

## Example

```javascript
exports.execute = function(context) {
    return new Promise(function(resolve, reject) {
        try {
            // s. https://code.visualstudio.com/Docs/extensionAPI/vscode-api
            var vscode = context.require('vscode');

            vscode.window.showInformationMessage('Hello, TM: ' + context.options.TM);
            vscode.window.showInformationMessage('Hello, MK: ' + context.options.MK);

            // this property can be used to store
            // data for this command only
            // 
            // this data will be available at the next execution(s)
            // while the current session
            context.state = 22121986;

            // this property can be used to store
            // data for this command and all the others commands
            // registrated by that extension
            // 
            // this data will be available at the next execution(s)
            // while the current session
            // 
            // HINT: the 'globalState' itself cannot be changed, but its properties!
            context.globalState.mycommand = 171081; 

            resolve(666);  // 666 is the optional
                           // result of the command
        }
        catch (e) {
            reject(e);
        }
    });

    // you also can return the result
    // directly instead of using a Promise
    // if your command runs SYNC
}
```

The `context` parameter implements the [ScriptCommandExecutionContext](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_commands_.scriptcommandexecutioncontext.html) interface.
