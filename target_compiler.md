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
| `dir`<sup>*</sup> | The custom output directory. Default is the workspace. |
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

s. [Programmatic Usage](http://lesscss.org/usage/#programmatic-usage)
