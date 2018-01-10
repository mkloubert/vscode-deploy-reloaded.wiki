[[Home]] >> [[Packages|Home#packages-]] >> Import git files to packages

# Import git files to packages

Imports files from git commits into a packages.

![Demo Import git files into package](https://raw.githubusercontent.com/mkloubert/vscode-deploy-reloaded/master/img/demo15.gif)

The following example will (only) handle the changes between the commits `9abcdef` (youngest) and `fedcba9` (oldest) of the branch `v1.0.0`:

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "Version 1.0.0",
                
                "git": {
                    "branch": "v1.0.0",
                    "from": "9abcdef",
                    "to": "fedcba9"
                },

                "targets": [ "My ZIP target" ]
            }
        ],

        "targets": [        
            {
                "name": "My ZIP target",
                "type": "zip",

                "dir": "E:/Projects/My Project/versions"
            }
        ]
    }
}
```

## Behavior

* if a deploy or pull operation is started, only the files that were added or modified in git will be handled 
* if a delete operation is started, only the files that were removed in git will be handled

## Possible values

### As string

A string has the format: `OPTION_1[:OPTION_2[:OPTION_3]]`:

#### 1 option

You can define a branch or a hash, with the commit from where to import the files from:

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "git": "myBranch",

                // ...
            },

            {
                "git": "9abcdef",

                // ...
            }
        ]
    }
}
```

#### 2 options

You can ...

* ... define a branch and a hash, with the commit from where to import the files from
* ... or define a two hashes, with the commits from where to import the files from (`YOUNGEST_HASH:OLDEST_HASH`)

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "git": "myBranch:9abcdef",

                // ...
            },

            {
                "git": "9abcdef:fedcba9",

                // ...
            }
        ]
    }
}
```

#### 3 options

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "git": "myBranch:9abcdef:fedcba9",

                // ...
            }
        ]
    }
}
```

### As object

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "git": {
                    "branch": "v1.0.0",
                    "from": "9abcdef",
                    "to": "fedcba9"
                },

                // ...
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `branch` | The custom branch. Default: `master` |
| `exclude` | git files to exclude (s. [node-glob](https://github.com/isaacs/node-glob)). If not defined, the `exclude` setting from underlying [package](https://github.com/mkloubert/vscode-deploy-reloaded/wiki#packages-) will be used. |
| `files` | git files to include (s. [node-glob](https://github.com/isaacs/node-glob)). If not defined, the `files` setting from underlying [package](https://github.com/mkloubert/vscode-deploy-reloaded/wiki#packages-) will be used. |
| `from` | The hash from where to start (youngest commit). Default: latest commit |
| `gitFilesOnly` | Only use files from git or not. Default: `(true)` |
| `to` | The hash where to stop (oldest commit). Default: Commit of `from` |
