[[Home]] >> [[Targets|Home#targets-]] >> Operations

# Operations

This page describes the supported operation types, which can be defined with `beforeDelete`, `beforeDeploy`, `beforePull`, `deleted`, `deployed`, `prepare` and `pulled` properties inside a [[target|Home#targets-]].

## Table of contents

* [Operations](#operations-)
  * [chrome](#chrome-)
  * [cleanup](#cleanup-)
  * [command](#command-)
  * [exec](#exec-)
  * [http](#http-)
  * [open](#open-)
  * [script](#script-)
  * [slack](#slack-)
  * [sql](#sql-)
  * [wait](#wait-)
* [prepare](#prepare-)

### Operations [[&uarr;](#table-of-contents)]

| Name | Description |
| ---- | --------- |
| `if` | [[(JavaScript) Code\|if]], which checks if operation should be executed or not. |
| `ignoreIfFail` | Continue if execution fails or not. Default: `(false)` |
| `name` | The custom (display) name. |
| `type` | The type. Default: `open` |

#### chrome [[&uarr;](#operations-)]

Executes a method for a DevTools compatible browser debugger, as implemented in [Google Chrome](https://www.google.de/chrome/index.html).

For the following example, you have to start a Chrome instance with the following parameters:

```bash
chrome --remote-debugging-port=9222
```

Settings:

```json
{    
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",

                "deployed": [
                    {
                        "type": "chrome",
                        "host": "localhost", "port": 9222,

                        "method": "Page.bringToFront"
                    },
                    {
                        "type": "chrome",
                        "host": "localhost", "port": 9222,

                        "method": "Page.reload",
                        "parameters": {
                            "ignoreCache": true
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
| `alwaysAskForPage` | Always ask for the browser page or not. Default: `(false)` |
| `debug` | Debug results or not. Default: `(true)` |
| `host` | The hostname, where the debugger runs. Default: `127.0.0.1` |
| `method` | The method to invoke (for more information s. [Chrome DevTools Protocol Viewer](https://chromedevtools.github.io/devtools-protocol/)). Default: `Page.reload` |
| `pages` | A regular expression, which filters page by their title. |
| `parameters` | Parameters for the method. |
| `port` | The TCP port, where the debugger runs. Default: `9222` |

#### cleanup [[&uarr;](#operations-)]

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
                        "type": "cleanup",
                        "dir": "./bin",
                        "include": [ "**" ],
                        "exclude": [ "**/*.log" ]
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir`<sup>*</sup> | The directory to cleanup. |
| `exclude` | One or more patterns of files to exclude. |
| `include` | One or more patterns of files to include. Default: `**` |
| `recursive` | Cleanup recursively or not. Default: `(true)` |

<sup>* supports [[placeholders|values]]</sup>

#### command [[&uarr;](#operations-)]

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
                        "type": "command",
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

#### exec [[&uarr;](#operations-)]

Executes a shell command inside the workspace.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "beforeDeploy": [
                    {
                        "type": "exec",
                        "command": "npm install"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `command`<sup>*</sup> | The (shell) command to execute. |
| `cwd`<sup>*</sup> | The custom working directory for the execution. Relative paths will be mapped to the root directory of the underlying workspace. |
| `maxBuffer` | Largest amount of data in bytes allowed on stdout or stderr. s. [NodeJS exec()](https://nodejs.org/api/child_process.html#child_process_child_process_exec_command_options_callback) |
| `noPlaceHolders` | Do not use [[placeholders\|values]] in `command` property. Default: `(false)` |
| `printOutput` | Print the result from stdout to output channel or not. Default: `(true)` |
| `timeout` | Execution timeout. s. [NodeJS exec()](https://nodejs.org/api/child_process.html#child_process_child_process_exec_command_options_callback) |

<sup>* supports [[placeholders|values]]</sup><br />

#### http [[&uarr;](#operations-)]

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

##### Body scripts [[&uarr;](#http-)]

A script file must have a public / exported `getBody()` function:

```javascript
exports.getBody = async function(args) {
    // return a string or Buffer
}
```

The `args` parameter uses the [HttpBodyModuleExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_targets_operations_http_.httpbodymoduleexecutionarguments.html) interface.

Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or the `.vscode` folder.

#### open [[&uarr;](#operations-)]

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

#### script [[&uarr;](#operations-)]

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
| `script`<sup>*</sup> | The path to the script file. Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or the `.vscode` folder. |

<sup>* supports [[placeholders|values]]</sup>

A script looks like that:

```javascript
exports.execute = async function(args) {
    // do the MAGIC here

    // from the configuration example
    // above 'args.options' would contain
    // 5979 as value
}
```

##### args

s. [ScriptTargetOperationExecutionArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_targets_operations_script_.scripttargetoperationexecutionarguments.html)

#### slack [[&uarr;](#operations-)]

Sends a notification to a one or more [Slack](https://slack.com/) channels.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "name": "My FTP target",                
                "type": "ftp",

                "deployed": [
                    {
                        "type": "slack",
                        
                        "channels": [ "<ID-OF-A-CHANNEL>" ],
                        "token": "<API-TOKEN>",
                        
                        "minimumNumberOfFiles": 2,
                        
                        "user": "mkloubert"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `channels`<sup>*</sup> | One or more channels to send notifications to. |
| `minimumNumberOfFiles` | The minimum number of handled files before a notification is send. Default: `1` |
| `token`<sup>*</sup> | The API token. |
| `user`<sup>*</sup> | The optional username that sends the notifications. |

<sup>* supports [[placeholders|values]]</sup><br />

#### sql [[&uarr;](#operations-)]

Executes SQL scripts.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "deployed": [
                    {
                        "type": "sql",
                        
                        "engine": "mysql",
                        "options": {
                            "host": "mysql.example.com",
                            "user": "dbUser",
                            "password": "P@assword123!", 
                            "database": "myDatabase"
                        },

                        "queries": [
                            "TRUNCATE TABLE `logs`"
                        ]
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `engine` | The [engine](#engine-) to use. |
| `options` | The [options](#options-) for the connection. |
| `queries` | One or more query to invoke. |

##### engine [[&uarr;](#sql-)]

| Name | Description |
| ---- | --------- |
| `mysql` | MySQL |
| `sql` | Microsoft SQL |

##### options [[&uarr;](#sql-)]

##### MySQL [[&uarr;](#options-)]

| Name | Description |
| ---- | --------- |
| `database` | The database to connect to. |
| `host` | The host. Default: `127.0.0.1` |
| `port` | The TCP port. Default: `3306` |
| `password` | The password. |
| `rejectUnauthorized` | Reject untrusted SSL connections or not. |
| `user` | The username. Default: `root` |

##### SQL (Microsoft SQL) [[&uarr;](#options-)]

| Name | Description |
| ---- | --------- |
| `database` | The database to connect to. |
| `driver` | The driver to use (for more information s. [mssql](https://www.npmjs.com/package/mssql#general-same-for-all-drivers)). Default: `tedious` |
| `encrypt` | Encrypt the connection or not. Default: `(false)` |
| `host` | The host. Default: `127.0.0.1` |
| `port` | The TCP port. Default: `1433` |
| `password` | The password. |
| `user` | The username. Default: `sa` |

#### wait [[&uarr;](#operations-)]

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

### prepare [[&uarr;](#table-of-contents)]

Operations, which are stored in `prepare` setting of a target, are executed before the operations of `beforeDeploy` and even if no file is going to be handled.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "test",

                "prepare": [
                    {
                        "type": "exec",
                        "command": "node install",

                        "onlyWhen": [ "deploy" ]
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `onlyWhen` | A list of one or more deploy events the entry is executed when. Possible values are: `delete`, `deploy` or `pull`. Default: `deploy` |
| `reloadFileList` | Reload list of files or not. Default: `(true)` |
