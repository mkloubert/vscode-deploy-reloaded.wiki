# vscode-deploy-reloaded wiki

## Table of contents

1. [Settings](#settings--)
   * [Targets](#targets-)

## Settings  [[&uarr;](#table-of-contents)]

Open (or create) your `settings.json` in your `.vscode` subfolder of your workspace.

Add a `deploy.reloaded` section:

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "Version 2.3.4",
                "description": "Package version 2.3.4",

                "files": [
                    "**/*.php",
                    "/*.json"
                ],
                "exclude": [
                    "tests/**"
                ],

                "deployOnSave": [ "My SFTP folder" ]
            }
        ],

        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "A SFTP folder",

                "host": "localhost", "port": 22,
                "user": "tester", "password": "password",

                "dir": "/my_package_files"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `clearOutputOnStartup` | Clear output on startup or not. Default: `(false)` |
| `commands` | A list of one or more script based [[commands\|commands]] to register to VS Code.  |
| `deployOnChange` | Activate or deactivate 'deploy on change' for all packages (s. [[Deploy on change\|deploy_on_change]]). Default: `(true)` |
| `deployOnSave` | Activate or deactivate 'deploy on save' for all packages. Default: `(true)` |
| `env` | [[Settings\|environment_settings]] for the environment of the current process. |
| `globals` | A list of variables that can be accessed globally (from scripts, e.g.). |
| `ignore` | An optional list of one or more [glob](https://github.com/isaacs/node-glob) pattern for files that should ignored, even if they are trying to be deployed. |
| `imports` | One or more settings to import (s. [[Imports\|imports]]). |
| `language` | The custom ID of the language to use (e.g. `en`, `de`). |
| `openOutputOnStartup` | Open the output window on after settings have been (re)loaded or not. Default: `(false)` |
| `packages` | One or more [package](#packages-) that describe which files of your workspace should be deployed. |
| `removeOnChange` | Activate or deactivate 'remove on change' for all packages. Default: `(true)` |
| `runBuildTaskOnStartup` | Run build task on startup or define the wait time, in milliseconds, after the build task should be run after startup. Default: `(false)` |
| `runGitPullOnStartup` | Run Git pull on startup or define the wait time, in milliseconds, after Git pull should be run after startup. Default: `(false)` |
| `startupCommands` | A list of one or more Visual Studio Code commands that should be run on startup. |
| `syncWhenOpen` | Activates or deactivates "sync when open" feature. Default: `(true)` |
| `targets` | One or more [target](#targets-) that describe where files can be deployed to. |
| `templates` | Settings for defining custom [[template / example\|templates]] repositories. |
| `timeToWaitBeforeActivateDeployOnChange` | The time (in milliseconds) to wait before activating 'deploy on change' feature. |
| `timeToWaitBeforeActivateRemoveOnChange` | The time (in milliseconds) to wait before activating 'remove on change' feature. |
| `values` | Defines one or more [[values\|values]] that can be accessed via placeholders, e.g. |

### Targets [[&uarr;](#settings--)]

A target describes where a file or package should be transfered to.

The extension supports the following target types:

* [[Amazon AWS S3 buckets\|target_s3bucket]]
* [[Azure blob storages\|target_azureblob]]
* [[Compiler\|target_compiler]]
* [[DropBox\|target_dropbox]]
* [[External Node.js based scripts\|target_script]]
* [[FTP\|target_ftp]]
* [[Local or shared network folders inside a LAN\|target_local]]
* [[SFTP\|target_sftp]]
* [[Slack\|target_slack]]
* [[SMTP mail\|target_mail]]
* [[ZIP file\|target_zip]]

There also some special target types you can use:

* [batch](target_batch)
* [each](target_each)
* [list](target_list)
* [map](target_map)
* [prompt](target_prompt)
* [switch](target_switch)
* [test](target_test)
