[[Home]] >> [[Targets|Home#targets-]] >> sftp

# SFTP

Deploys to a SFTP server.

## Table of contents

1. [Settings](#settings-)
2. [Modes for specific files](#modes-for-specific-files-)
3. [Commands](#commands-)
4. [Event scripts](#event-scripts-)
5. [Examples](#examples-)
   * [Azure](#azure-)

## Settings [[&uarr;](#table-of-contents)]

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "A SFTP folder",

                "dir": "/my_package_files",
                "host": "localhost",
                "user": "tester", "password": "password"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `agent`<sup>*</sup> | Name or path to ssh-agent for ssh-agent-based user authentication. s. [ssh2 module](https://github.com/mscdex/ssh2#client-methods) |
| `agentForward` | Set to `(true)` to use OpenSSH agent forwarding (`auth-agent@openssh.com`) for the life of the connection. `agent` property must also be set to use this feature. Default: `(false)` |
| `alwaysAskForPrivateKeyPassphrase` | Always ask for private key passphrase and do not cache. Default: `(false)` |
| `alwaysAskForPassword` | Always ask for password and do not cache, if no password is defined. Default: `(false)` |
| `alwaysAskForUser` | Always ask for uasername and do not cache, if no user is defined. Default: `(false)` |
| `askForPassword` | Ask for password. Default: `(false)` |
| `askForPrivateKeyPassphrase` | Ask for private key passphrase and cache. Default: `(false)` |
| `askForUser` | Ask for username. Default: `(false)` |
| `beforeUpload`<sup>*</sup> | The path to an [(event) script](#beforeupload), which is executed BEFORE a file is going to be uploaded. Relative paths will be mapped to the `.vscode` subfolder of the workspace or the `.vscode-deploy-reloaded` folder inside the user's home directory. |
| `beforeUploadOptions` | Options for the script defined in `beforeUpload`. |
| `commands` | One or more [commands](#commands), which should be executed on the server. |
| `debug` | Activate logging for [ssh2-sftp-client](https://github.com/jyu213/ssh2-sftp-client) module and write those logs to `.vscode-deploy-reloaded/.logs` sub folder inside the user's home directory. Default: `(false)` |
| `dir`<sup>*</sup> | The remote directory on the server. Default: `/` |
| `hashAlgorithm`<sup>*</sup> | The algorithm to use to verify the fingerprint of a host. Default: `md5` |
| `hashes` | The optional list of one or more fingerprints, that are used to verify the host. If not defined any host will be accepted. |
| `host`<sup>*</sup> | The host address of the server. Default: `127.0.0.1` |
| `modes` | Defines the [chmod](https://en.wikipedia.org/wiki/Chmod) access permission value for the targets files on server. s. [Modes for specific files](#modes-for-specific-files). |
| `password` | The password. |
| `port`<sup>*</sup> | The TCP port of the server. Default: `22` |
| `privateKey`<sup>*</sup> | The path to the private key file, if authentification should be done via SSH key. Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` sub folder) or the `.vscode` folder. |
| `privateKeyPassphrase` | The passphrase for the key file, if needed. |
| `readyTimeout`<sup>*</sup> | How long (in milliseconds) to wait for the SSH handshake to complete. Default `20000` |
| `supportsDeepDirectoryCreation` | Server supports deep directory creation or not. Default: `(false)` |
| `tryKeyboard` | Try keyboard-interactive user authentication if primary user authentication method fails. Default: `(false)` |
| `uploaded`<sup>*</sup> | The path to an [(event) script](#uploaded), which is executed AFTER a file has been uploaded or tried to be uploaded. Relative paths will be mapped to the `.vscode` subfolder of the workspace or the `.vscode-deploy-reloaded` folder inside the user's home directory. |
| `uploadedOptions` | Options for the script defined in `uploaded`. |
| `user` | Username. Default: `anonymous` |

<sup>* supports [[placeholders|values]]</sup>

## Modes for specific files [[&uarr;](#table-of-contents)]

All values are octal!

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "name:": "MY_SFTP1",
                "type": "sftp",

                "modes": {
                    "/**/*.php": 666,
                    "/**/*.txt": 777,
                }
            },

            {
                "name:": "MY_SFTP2",
                "type": "sftp",

                "modes": 777
            }
        ]
    }
}
```

## Commands [[&uarr;](#table-of-contents)]

The following example will execute commands on a [Linux](https://en.wikipedia.org/wiki/Linux) server:

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "dir": "rm -r /var/www/my_files/*",

                "commands": {
                    "connected": [
                        "rm -r /var/www/my_files/*",

                        {
                            "command": "whoami",
                            "writeOutputTo": "current_bash_user",
                            "executeBeforeWriteOutputTo": " $v['current_bash_user'].trim() "
                        }
                     ],

                    "beforeUpload": [
                        "rm ${remote_file}"
                    ],

                    "uploaded": [                        
                        "chmod 664 ${remote_file}",
                        "chown ${current_bash_user} ${remote_file}"
                    ]
                }
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `beforeDelete` | Commands to invoke BEFORE a file is going to be deleted. |
| `beforeDownload` | Commands to invoke BEFORE a file is going to be downloaded. |
| `beforeUpload` | Commands to invoke BEFORE a file is going to be uploaed. |
| `connected` | Commands to invoke AFTER a connection has been established. |
| `deleted` | Commands to invoke AFTER a file has been deleted. |
| `downloaded` | Commands to invoke AFTER a file has been downloaded. |
| `encoding` | The (output) encoding of the commands. |
| `uploaded` | Commands to invoke AFTER a file has been uploaded. |

Instead of using string values for commands, you can define setting objects, which provide more feature:

| Name | Description |
| ---- | --------- |
| `command`</sup>*</sup> | The command to execute. |
| `executeBeforeWriteOutputTo` | The (JavaScript) code to execute before output is written via 'writeOutputTo' setting. The result of the execution will be used as value to write. |
| `writeOutputTo` | The name of the [[placeholder\|values]] where to write the output to. The placeholder will be available for all upcoming executions. |

<sup>* supports [[placeholders|values]]</sup>

### Values

The following, additional [placeholders](values) are also supported:

| Name | Description | Supported engine(s) |
| ---- | --------- |:---------:|
| `remote_dir` | The directory of the remote file. |
| `remote_file` | The full path of the remote file. |
| `remote_name` | The (base) name of the remote file. |

## Event scripts [[&uarr;](#table-of-contents)]

### beforeUpload

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",

                "beforeUpload": "./beforeUploadToSFTP.js",
                "beforeUploadOptions": 5979
            }
        ]
    }
}
```

The `beforeUploadToSFTP.js` file should look like that:

```javascript
// s. https://code.visualstudio.com/docs/extensionAPI/vscode-api
const vscode = require('vscode');

exports.execute = async function(args) {
    // args.options === 5979 (s. 'beforeUploadOptions' above)

    // raw SFTP connection is stored in
    // args.context.connection (s. https://github.com/jyu213/ssh2-sftp-client)

    vscode.window.showInformationMessage('File ' + args.context.file + ' is going to be uploaded...');

    // return (false) if the
    // file should NOT be uploaded
};
```

`args` implements the [SFTPBeforeUploadModuleExecutorArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_plugins_sftp_.sftpbeforeuploadmoduleexecutorarguments.html) interface.

### uploaded

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",

                "uploaded": "./uploadedToSFTP.js",
                "uploadedOptions": 23979
            }
        ]
    }
}
```

The `uploadedToSFTP.js` file should look like that:

```javascript
// s. https://code.visualstudio.com/docs/extensionAPI/vscode-api
const vscode = require('vscode');

exports.execute = async function(args) {
    // args.options === 23979 (s. 'uploadedOptions' above)

    // raw SFTP connection is stored in
    // args.context.connection (s. https://github.com/jyu213/ssh2-sftp-client)

    if (args.context.error) {
        vscode.window.showErrorMessage('File ' + args.context.file + ' could not be uploaded: ' + args.context.error);

        return true;  // indicates that error has been
                      // handled by script and should NOT
                      // be rethrown; otherwise return nothing
    }

    vscode.window.showInformationMessage('File ' + args.context.file + ' has been uploaded.');
};
```

`args` implements the [SFTPUploadedModuleExecutorArguments](https://mkloubert.github.io/vscode-deploy-reloaded/interfaces/_plugins_sftp_.sftpuploadedmoduleexecutorarguments.html) interface.

## Examples [[&uarr;](#table-of-contents)]

### Using key file

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "SFTP target with key file",

                "dir": "/my_package_files",
                "host": "localhost",

                "user": "mkloubert",
                "privateKey": "/.ssh/id_rsa"
            }
        ]
    }
}
```
