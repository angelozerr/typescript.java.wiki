# New and Noteworthy 1.2.0

Here's a list of the most noteworthy things in the typescript.java `1.2.0` release which is available for download since ?. You can see [issues for 1.2.0](https://github.com/angelozerr/typescript.java/milestones/1.2.0)

# TypeScript 2.1.6 & 2.2.0

TypeScript `2.1.6` and `2.2.0` is available as embedded TypeScript. You can benefit with `2.1.6` like completion on path:

![TypeScript Completion On Path](images/TypeScriptCompletionOnPath.png)

# TypeScript Editor

## TextMate

By default, The syntax coloring of the [TypeScript Editor](Editor-Features) is very basic: 

![NoText MateSyntax Coloring](images/NoTextMateSyntaxColoring.png)

You can now have advanced syntax coloring like this:

![TextMate Syntax Coloring Light](images/TextMateSyntaxColoringLight.png)

To benefit with this advanced syntax coloring, you must activate TextMate support:

![TextMate Preferences](images/TextMatePreferences.png)

Here a sample with JSX:

![TextMate Syntax Coloring Light JSX](images/TextMateSyntaxColoringLightJSX.png) 

If you activate `Dark` theme:

![TextMate Preferences](images/AppearancePreferences.png)

Your editor will look like this:

![TextMate Syntax Coloring Dark](images/TextMateSyntaxColoringDark.png)

Technically, the [TypeScript Editor](Editor-Features) consume a `TypeScript TextMate grammar` like VSCode does. It uses [textmate.java](https://github.com/angelozerr/textmate.java). This project is an experimental project and I hope [this Eclipse proposal](https://projects.eclipse.org/proposals/textmate-support-eclipse-ide-textmate4e) will be accepted . It's not perfect and there are some bugs so please give me feedback, bugs at [here](https://github.com/angelozerr/textmate.java/issues)! 

## Quick fixes

Quick fixes are now available since `TypeScript 2.1.4` provides the `code fixes` feature. Here a sample with `TypeScript 2.2.0` which provides `import code fix`:

![Import](images/CodeFixImport.gif)

See [Editor CodeFixes](Editor-CodeFixes) to see the available `code fixes`.  

## tslint integration

[tslint](https://github.com/palantir/tslint) integration works now with [TypeScript Plugins](TypeScript-Plugins). The `tslint` validation can be done when you are `typing in the editor` or when you `compile` TypeScript.

![tslint demo](images/TslintDemo.gif)

See [TypeScript Plugins](TypeScript-Plugins) section to enable tslint.

## Open Implementation

Since `TypeScript 2.1.0`, TypeScript provides `Open implementation` feature that you can use with `Ctrl+T`:

![TypeScript Open Implementation](images/OpenImplementationDemo.gif)

## Format on Save

Format can be done now when you save your TypeScript editor. To do that, you must activate the Save Actions from the `TypeScript / Editor / Save Actions` project properties:

![Format on save](images/TypeScriptEditorFormatOnSave.png)

# Automatic Type Acquisition (ATA)

Here a basic demo with `Automatic Type Acquisition (ATA)`:

![ATA Demo](images/ATADemo.gif)

See [ATA](ATA) for more information.