# Code fixes

Since `TypeScript 2.1.4`, TypeScript provides the `code fixes` feature available with the `getCodeFixes` tsserver command. Each TypeScript version provides new available `code fixes`.

Here a list of available `code fixes` according the TypeScript version.

## TypeScript 2.1.4

### Super fixes

![Import](images/CodeFixSuper.gif)

## TypeScript 2.2.x

TypeScript 2.2.x is not released for the moment, you can install with `npm install typescript@next` and configure [TypeScript Runtime](Configuration#configure-typescript)

### Import fixes

![Import](images/CodeFixImport.gif)

### Unused Identifiers fixes

To enable those `code fixes`, you need to configure your `tsconfig.json` like this:

```json
{
	"compilerOptions": {
		"noUnusedLocals": true,
		"noUnusedParameters": true
	}
}
```

![Import](images/CodeFixUnusedIdentifiers.gif)

See [this Unused identifiers compiler code  PR](https://github.com/Microsoft/TypeScript/pull/9200/files#diff-9470d70fa0ff1996ba24401c187ed403) to see samples. 