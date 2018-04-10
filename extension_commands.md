[[Home]] >> [[Settings|Home#settings--]] >> Extension commands

# Extension commands

A list of useful commands provided by the extension, which can be used by [buttons](buttons), e.g.

For a full list, execute `Deploy Reloaded: Tools ...`, select `Quick code execution ...` and execute `$commands`. Commands, provided by the extension, should have a `extension.deploy.reloaded.` prefix.

## extension.deploy.reloaded.deletePackageFiles

```typescript
function deletePackageFiles (
    packageNames: string | string[],
    targetNames: string | string[]
) { }
```

## extension.deploy.reloaded.deployPackageFiles

```typescript
function deployPackageFiles (
    packageNames: string | string[],
    targetNames: string | string[]
) { }
```

## extension.deploy.reloaded.pullPackgeFiles

```typescript
function pullPackgeFiles (
    packageNames: string | string[],
    targetNames: string | string[]
) { }
```
