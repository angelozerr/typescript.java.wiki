# Why TypeScript IDE?

It exists 2 famous `Eclipse TypeScript` which works well:

 * [TypEcs](http://typecsdev.com/).
 * [Eclipse TypeScript](https://github.com/palantir/eclipse-typescript).
 
So why developing an another Eclipse plugin for [TypeScript](https://www.typescriptlang.org/). What is the difference between [typescript.java](https://github.com/angelozerr/typescript.java) and those 2 existing plugins? The main motivation is to support [Angular2](https://angular.io/) inside Eclipse which uses [tsconfig.json](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) with [Angular2 Eclipse](https://github.com/angelozerr/angular2-eclipse).

Please read [Why TypeScript IDE?](Why-TypeScript-IDE) for more information.

`TypeScript IDE` provides 2 main features:

 * a [TypeScript Editor](Editor-Features) which provides TypeScript completion, validation hover, etc for TypeScript files (`*.ts`), JSX files (`*.jsx`/`*.tsx`) and even simple JavaScript file since TypeScript 1.8 supports it (Salsa).
 * a [TypeScript Compiler](TypeScript-Compiler) to [compile on save](TypeScript-Compiler#compile-on-save), or [build on save](TypeScript-Compiler#build-on-save) TypeScript `*.ts`/`*.tsx` files to emited `*.js`/`*.js.map` files

# Installation

See [Installation Update Site](Installation Update Site)

# Configuration

See [Configuration](Configuration)

# Demo

Here a short demo with [TypeScript Editor](Editor-Features) and [TypeScript Compiler](TypeScript-Compiler) features :

![TypeScript IDE Demo](images/TypeScriptIDEDemo.gif)