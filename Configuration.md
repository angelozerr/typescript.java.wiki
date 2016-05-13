# Configure Node.js

When you install TypeScript, you can benefit with:

 * a TypeScript server [tsserver](https://github.com/Microsoft/TypeScript/blob/master/lib/tsserver.js) which consumes [TypeScript Language API](https://github.com/Microsoft/TypeScript/wiki/Using-the-Language-Service-API) to provide services like completion, validation, hover, hyperlink for TypeScript files.
 * a TypeScript compiler [tsc](https://github.com/Microsoft/TypeScript/blob/master/lib/tsc.js) to compile `*.ts`/`*.tsx` files to `*.js`/`*.js.map` files.
 
 Those 2 command requires [node.js](https://nodejs.org/en/). `TypeScript IDE` gives you the capability to use:
 
 * the `embedded node.js` (by default) if you don't want to install node.js
 * or choose `your installed node.js`.

![Configure Node](images/ConfigureNode.png)

# Configure TypeScript

TypeScript IDE provides:

 * a server with `tsserver` for completion, hyperlink.
 * a compiler with `tsc` to compile `*.ts`/`*.tsx` files to `*.js`/`*.js.map` files.

You can use 

 * the `embedded typeScript` bundle.
 * or choose your `typescript` bundle (that you can download with `npm install typescript` in your project).
 
## Server

![Configure TypeScript Server](images/ConfigureTypeScriptServer.png)

## Compiler

![Configure TypeScript Compiler](images/ConfigureTypeScriptCompiler.png)

Please see [TypeScript Compiler](TypeScript-Compiler) section for more information.

# Configure Build Path

If you wish to :

 * validate your ts files when you save your editor.
 * compile your ts files.
 
 Please see [Build Path](TypeScript-BuildPath) section for more information.