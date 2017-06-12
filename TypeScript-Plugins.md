# TypeScript Plugins

[Language Service Plugins with Proxies](https://github.com/Microsoft/TypeScript/issues/11976) is [planned for TypeScript 2.3](https://github.com/Microsoft/TypeScript/wiki/Roadmap#23-may-2017). This feature gives the capability to extend TypeScript tsserver completion, definition, diagnostics, etc with custom plugins. Today it exists 2 plugins :

 * [Angular2 language service](https://github.com/angular/angular/issues/7482) which provide completion, definition, diagnostics for @Component/template
 * [tslint language service](https://github.com/angelozerr/tslint-language-service) which provides diagnostics, codefix by consuming [tslint](https://github.com/palantir/tslint).
 
# Enable tslint

Here the step to enable tslint:

 * activate [tsserver-plugins](https://github.com/angelozerr/tsserver-plugins) if you are consuming TypeScript < 2.2.1.
 
![](images/TSLintLanguageServiceEnableTsserverPlugins.png)

 * the **node_modules** of your TypeScript Runtime must contain [tslint](https://github.com/palantir/tslint) and [tslint language service](https://github.com/angelozerr/tslint-language-service) like this [node_modules](https://github.com/angelozerr/typescript.java/tree/master/core/ts.repository/node_modules). If you are consuming last version of embedded TypeScript, it will work directly.
 
  * declare your tsconfig.json like this:

```json
{
  "compilerOptions": {
    "plugins": [
            { "name": "tslint-language-service"}
        ]
  }
}
```

After you will benefit with tslint:

 * when you are `typing` in the editor and benefit too with `quick fixes`.
 * when you [compile TypeScript](https://github.com/angelozerr/typescript.java/wiki/TypeScript-Compiler)
 
 Here a demo with tslint:
 
 ![tslint demo](images/TslintDemo.gif)