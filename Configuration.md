# Configure Node.js

When you install TypeScript, you can benefit with:

 * a TypeScript server [tsserver](https://github.com/Microsoft/TypeScript/blob/master/lib/tsserver.js) which consumes [TypeScript Language API](https://github.com/Microsoft/TypeScript/wiki/Using-the-Language-Service-API) to provide services like completion, validation, hover, hyperlink for TypeScript files.
 * a TypeScript compiler [tsc](https://github.com/Microsoft/TypeScript/blob/master/lib/tsc.js) to compile `*.ts`/`*.tsx` files to `*.js`/`*.js.map` files.
 
 Those 2 command requires [node.js](https://nodejs.org/en/). `TypeScript IDE` gives you the capability to use:
 
 * the `embedded node.js` (by default) if you don't want to install node.js
 * or choose `your installed node.js`.

To customize the `Node.js version` that you wish to use, you can do it with project `TypeScript / Node.js` preference page:

![Configure Node](images/ConfigureNode.png)

# Configure TypeScript

TypeScript IDE provides:

 * a client which consumes with `tsserver` to provide completion, hyperlink, etc for TypeScript.
 * a compiler with `tsc` to compile `*.ts`/`*.tsx` files to `*.js`/`*.js.map` files.

You can use 

 * the `embedded typeScript` bundle.
 * or choose your `typescript` bundle (that you can download with `npm install typescript` in your project).

To customize the `TypeScript version` that you wish to use, you can do it with project `TypeScript / Runtime` preference page:

![Configure TypeScript Runtime](images/ConfigureTypeScriptRuntime.png)

This page gives you the capability to trace request/response tsserver, which can be helpful to discovers some bugs. 

Please see [TypeScript Compiler](TypeScript-Compiler) section for more information.

# Configure Build Path

If you wish to compile, build on save, please see [Build Path](TypeScript-BuildPath) section for more information.