[[Home]] >> [[Targets|Home#targets-]] >> Operations

# Operations

This page describes the supported operation types, which can be defined with `beforeDeploy` and `deployed` properties inside a [[target|Home#targets-]].

## Table of contents

* [command](#command-)
* [http](#http-)
* [open](#open-)
* [script](#script-)
* [wait](#wait-)

### command [[&uarr;](#table-of-contents)]

Executes a Visual Studio Code command.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "beforeDeploy": [
                    {
                        "type": "vscommand",
                        "command": "workbench.action.tasks.build"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `arguments` | One or more optional argument for the execution. |
| `command`<sup>*</sup> | The ID of the command to execute. |

<sup>* supports [[placeholders|values]]</sup>

### http [[&uarr;](#table-of-contents)]

Does a [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) request.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "name": "My site",

                "host": "mysite.example.com",
                "user": "mkloubert", "password": "P@assword123!",

                "deployed": [
                    {
                        "type": "http",
                        
                        "url": "https://mysite.example.com/flush_cache.php",
                        "headers": {
                            "Authorization": "Basic bWtsb3ViZXJ0OlBhdWxpbmFaU3V4"
                        }
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `body`<sup>*</sup> | The body or the path to [a script](#body-scripts-) that returns the body to send. |
| `headers`<sup>**</sup> | The object that contains the request headers and their values by properties. |
| `isBodyBase64` | Is value in `body` property [Base64](https://en.wikipedia.org/wiki/Base64) encoded or not. Default: `(false)` |
| `isBodyScript` | Is value in `body` property the path to a script that returns the body to send or not. Default: `(false)` |
| `method` | The HTTP request method. Default: `GET` |
| `noPlaceholdersForTheseHeaders` | A list of one or more header names, where [[placeholders\|values]] should not be applied to. This can also be a boolean value that indicates if the feature should be enabled for all headers or not. Default: `(true)` |
| `options` | The value or object for the body script. |
| `password` | The password for [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). |
| `url` | The URL to call. |
| `username` | The username for [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). |

<sup>* supports [[placeholders|values]], but only if script (`isBodyScript` = `(true)`)</sup><br />
<sup>** supports [[placeholders|values]]</sup>

#### Body scripts [[&uarr;](#http-)]

A script file must have a public / exported `getBody()` function:

```javascript
exports.getBody = function(args) {
    // return a string or Buffer
    // directly or as Promise (if async)
}
```

The `args` parameter uses the [HttpBodyModuleExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_targets_operations_http_.httpbodymoduleexecutionarguments.html) interface.

### open [[&uarr;](#table-of-contents)]

Opens a target, like an executable or a website.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "deployed": [
                    {
                        "type": "open",
                        "target": "https://github.com/mkloubert"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `target`<sup>*</sup> | The thing that should be opened. Can be a URL, file or executable. |
| `wait` | Wait until execution has been finished or not. Default: `(true)` |

<sup>* supports [[placeholders|values]]</sup><br />

Or shorter: 

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                // ...

                "deployed": [
                    "https://github.com/mkloubert"
                ]
            }
        ]
    }
}
```

### script [[&uarr;](#table-of-contents)]

Runs a script from a file.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "beforeDeploy": [
                    {
                        "type": "script",
                        
                        "script": "./my_beforeDeploy_script.js",
                        "options": 5979 
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `options` | Additional options for the script execution. |
| `script` | The path to the script file. |

A script looks like that:

```javascript
exports.execute = function(args) {
    // do the MAGIC here

    // from the configuration example
    // above 'args.options' would contain
    // 5979 as value

    // return NOTHING or a Promise
    // to indicate an ASYNC execution
}
```

#### args

s. [ScriptTargetOperationExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_targets_operations_script_.scripttargetoperationexecutionarguments.html)

### wait [[&uarr;](#table-of-contents)]

Waits a number of milliseconds, before the next operation is executed.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "beforeDeploy": [
                    {
                        "type": "wait",
                        "time": 1000
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `time` | The number of milliseconds to wait before next operation is invoked. |
