# TypeScript Compiler

`TypeScript IDE` provides 2 means to compile ts files : 

 * with a launch `Run As -> Compile TypeScript`.
 * when ts file is saved (compile/build on save). 

## With Launch

If you select `tsconfig.json`, you can do `Run As -> Compile TypeScript` to execute `tsc` with the given TypeScript project to compile ts files:

![LaunchCompileRunAs](images/LaunchCompileRunAs.png)
 
If you wish to use `watch mode` of `tsc`, you can add watch property in the tsconfig.json:
 
![LaunchCompileRunAs](images/LaunchCompileRunAsWatch.png)

## On save

To compile/build on save you need to enable `Compile on save?` in the project properties `TypeScript/Compiler`:

![Add TypeScript Builder](images/CompileOnSaveAddTypeScriptBuilder.png)

Please note that `TypeScript` menu item appears if your project is a TypeScript project. See [BuildPath](TypeScript-BuildPath) for more information.
 
This action add the `TypeScript Builder` to the project:

![CompileOnSave TypeScript Builder](images/imagesCompileOnSaveTypeScriptBuilder.png)

After that you need to activate `Project / Build Automatically`:

![Build Automatically](images/CompileOnSaveBuildAutomatically.png)
 
to execute `TypeScript Builder` when any ts files are saved.

### Compile on save

Compile on save means compile ts file which is saved.

Here a demo with compile on save:

![CompilationOnSave Demo](images/CompilationOnSaveDemo.gif)

### Build on save

Build on save means compile the whole ts file of tsconfig.json when a ts file (which belongs to tsconfig.json) is saved. Pay attention, it can be slow, but if you use "outFile" insid eyour tsconfig.json, it can be helpful.

Here a demo with build on save:

![BuildOnSave Demo](images/BuildOnSaveDemo.gif)