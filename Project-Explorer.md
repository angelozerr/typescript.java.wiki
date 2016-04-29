# Navigator Explorer

Generally, when you compile TypeScript a `app.ts` file, it generates `app.js` and `app.js.map` files. The `Navigator Explorer` displays the 3 files in the same hierarchy:

![Compiled Files Without Filter And Without Classification](images/CompiledFilesWithoutFilterAndWithoutClassification.png)

# Project Explorer

## Content - TypeScript Elements

If you use `Project Explorer`, you can see the compiled files `app.js` and `app.js.map` inside the `app.ts`:

![Compiled Files Without Filter And With Classification](images/CompiledFilesWithoutFilterAndWithClassification.png)

This behaviour comes from that `TypeScript Elements` content is checked (only available for `Project Explorer`). You can disable it, by configuring the `Project Explorer` with `Custom View menu`:
  
![Compiled Files Custom View Menu](images/CompiledFilesCustomViewMenu.png)

And select `Content tab`:

![Compiled Files Custom View Content Tab](images/CompiledFilesCustomViewMenuContentTab.png)

## Filters

You can hide the `app.js` and `app.js.map` which are hosted in the same folder than `app.ts`:

![Compiled Files With Filter And With Classification](images/CompiledFilesWithFilterAndWithClassification.png)

To do that, you must check the `TypeScript filter` (available with the `Custom View menu`):

![Compiled Files Custom View Filters Tab](images/CompiledFilesCustomViewMenuFiltersTab.png)

## TypeScript Resources

When your project follows the [TypeScript Nature](https://github.com/angelozerr/typescript.java/wiki/TypeScript-BuildPath#typescript-nature) rule, the `Project Explorer` displays the `TypeScript Resources` node:

![TypeScript Nature Inside Project Explorer](images/TypeScriptNatureInsideProjectExplorer.png)

See [Build Path](https://github.com/angelozerr/typescript.java/wiki/TypeScript-BuildPath#what-is-build-path) for more information.