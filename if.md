[[Home]] >> if

# if

Many settings like [shell commands](https://github.com/mkloubert/vscode-deploy-reloaded/wiki/execute_on_startup), [packages](https://github.com/mkloubert/vscode-deploy-reloaded/wiki#packages-) or [targets](https://github.com/mkloubert/vscode-deploy-reloaded/wiki#targets-) support an `if ` property, which contains JavaScript code which indicates if a setting is currently available/usable or not.

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " !require('fs').existsSync( $v['workspaceroot'] + '/node_modules' ) "
            }
        ]
    }
}
```

The upper [shell command](https://github.com/mkloubert/vscode-deploy-reloaded/wiki/execute_on_startup) is only executed, if NO `node_modules` folder is found in the root directory of the underlying workspace.

## Constants

### $ctx

A special object of the underlying setting / object.

### $v

An object that stores all [[placeholders|values]], which are available in that context as object.

The variable names can be accessed as properties in lower case format.

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " require('fs').existsSync( $v['workspaceroot'] + '/package.json' ) "
            }
        ]
    }
}
```

## Functions

### $e

Short version of JavaScript's [eval](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval).

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " $e( \" $r('fs').existsSync( $v['workspaceroot'] + '/composer.json' \" ) "
            }
        ]
    }
}
```

### $r

Short version of NodeJS's [require](https://nodejs.org/api/modules.html#modules_require), which includes a module the same way, as you are working as extension code. This makes [extension modules](https://mkloubert.github.io/vscode-deploy-reloaded) and [modules from package.json](https://github.com/mkloubert/vscode-deploy-reloaded/blob/master/package.json) also available for you

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " $r('fs').existsSync( $v['workspaceroot'] + '/composer.json' ) "
            }
        ]
    }
}
```

## Modules

### $h

The [helper module](https://mkloubert.github.io/vscode-deploy-reloaded/modules/_helpers_.html) of that extension.

```json
{
    "deploy.reloaded": {
        "executeOnStartup": [
            {
                "command": "npm install",
                "if": " 'my_project' === $h.normalizeString( $v['workspace'] ) "
            }
        ]
    }
}
```
