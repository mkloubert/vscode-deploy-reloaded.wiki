[[Home]] >> [[Settings|Home#settings--]] >> Ignore files

# Ignore files

With `ignore` setting, files can be ignored globally by using [minimatch](https://github.com/isaacs/minimatch) patterns.

```json
{
    "deploy.reloaded": {
        "ignore": [
            "**/*.ts",
            "**/*.less"
        ]
    }
}
```

## Files and directories ignored by default

* setting folder (`.vscode`) ... behavior can be changed, by setting `ignoreSettingsFolder` to `(false)`
* `.git` folder ... behavior can be changed, by setting `ignoreGitFolder` to `(false)`
* `.svn` folder ... behavior can be changed, by setting `ignoreSvnFolder` to `(false)`
