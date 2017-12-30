[[Home]] >> [[Targets|Home#targets-]] >> compiler

# Compiler

Compiles files.

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "coffeescript"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `compiler`<sup>*</sup> | The [compiler](#compilers) to use. |
| `dir`<sup>*</sup> | The custom output directory. Relative paths will be mapped to the root directory if the underlying workspace. |
| `options` | Additional options for the compiler. |

<sup>* supports [[placeholders|values]]</sup>

## Compilers

### CoffeeScript

Valid values for `compiler` property:
* `coffee`
* `coffeescript`

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "coffee"
            }
        ]
    }
}
```

#### Additional options

| Name | Description |
| ---- | --------- |
| `encoding`<sup>*</sup> | The encoding of / for the files. Default: `utf8` |
| `extension`<sup>*</sup> | The custom file extension for the output files to use. Default: `js` |

<sup>* supports [[placeholders|values]]</sup>

### HTMLMinifier

Valid values for `compiler` property:
* `html-minifier`
* `html-min`
* `htmlminifier`
* `htmlmin`

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "htmlmin"
            }
        ]
    }
}
```

#### Additional options

| Name | Description |
| ---- | --------- |
| `deleteSources` | Delete source files or not. Default: `(false)` |
| `encoding`<sup>*</sup> | The encoding of / for the files. Default: `utf8` |
| `extension`<sup>*</sup> | The custom file extension for the output files to use. Default: `min.html` |

<sup>* supports [[placeholders|values]]</sup>

### LESS

Valid values for `compiler` property:
* `less`

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "less"
            }
        ]
    }
}
```

#### Additional options

| Name | Description |
| ---- | --------- |
| `encoding`<sup>*</sup> | The encoding of / for the files. Default: `utf8` |
| `extension`<sup>*</sup> | The custom file extension for the output files to use. Default: `css` |

<sup>* supports [[placeholders|values]]</sup>

For more options: s. [Programmatic Usage](http://lesscss.org/usage/#programmatic-usage)

### Pug

Valid values for `compiler` property:
* `pug`

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "pug"
            }
        ]
    }
}
```

#### Additional options

| Name | Description |
| ---- | --------- |
| `encoding`<sup>*</sup> | The encoding of / for the files. Default: `utf8` |
| `extension`<sup>*</sup> | The custom file extension for the output files to use. Default: `html` |

<sup>* supports [[placeholders|values]]</sup>

For more options: s. [API reference](https://pugjs.org/api/reference.html)

### UglifyJS

Valid values for `compiler` property:
* `uglifyjs`
* `uglify-js`

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "compiler",
                "compiler": "uglify-js"
            }
        ]
    }
}
```

#### Additional options

| Name | Description |
| ---- | --------- |
| `deleteSources` | Delete source files or not. Default: `(false)` |
| `encoding`<sup>*</sup> | The encoding of / for the files. Default: `utf8` |
| `extension`<sup>*</sup> | The custom file extension for the output files to use. Default: `min.js` |

<sup>* supports [[placeholders|values]]</sup>
