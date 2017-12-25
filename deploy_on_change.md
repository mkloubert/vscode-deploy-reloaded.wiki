[[Home]] >> [[Packages|Home#packages-]] >> Deploy on change

# Deploy on change

For example: You develope a website and you use preprocessors like [less](http://lesscss.org/) or JavaScript compilers like [TypeScript](https://www.typescriptlang.org/).

In combination with extensions like [Easy LESS](https://marketplace.visualstudio.com/items?itemName=mrcrowl.easy-less), you can create CSS output automatically, when you save your LESS files in VS Code.

The problem is, that you have to deploy the CSS files manually.

And this is "deploy on change" feature is for!

In the following example, all `.css` and `.js` files will be deployed to `My test target` if they are changed.

```json
{
    "deploy.reloaded": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": true,

                "files": [
                    "**/*.css",
                    "**/*.js"
                ],

                "targets": [ "My test target" ]
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```
