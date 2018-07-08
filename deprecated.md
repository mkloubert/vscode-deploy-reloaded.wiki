[[Home]] >> Deprecated

# Deprecated

## NPM modules

### [uuid](https://www.npmjs.com/package/uuid)

Will be removed after: `October 8th, 2018`

Replace code like

```javascript
const UID = args.require('uuid').v4();
```

with something like

```javascript
const UID = args.require('./helpers').uuid('v4');
```

For more information, s. [vscode-helpers](https://github.com/mkloubert/vscode-helpers#uuid-).
