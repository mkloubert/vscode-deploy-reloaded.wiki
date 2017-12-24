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
