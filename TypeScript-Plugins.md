# TypeScript Plugins

 * enable tsserver-plugins. See https://github.com/angelozerr/tsserver-plugins
 
![](images/TSLintLanguageServiceEnableTsserverPlugins.png)

 * check your node_modules of your TypeScript runtime contains same hierarchy than https://github.com/angelozerr/typescript.java/tree/master/core/ts.repository/node_modules (if you are using last version of embedded TypeScript, it will worù) 
 
  * declare your tsconfig.json like this:
  
[tsserver-plugins](https://github.com/angelozerr/tsserver-plugins)

```json
{
  "compilerOptions": {
    "plugins": [
            { "name": "tslint-language-service"}, 
            { "name": "@angular/language-service"}
        ]
  }
}
```

After you will benefit with tslint.