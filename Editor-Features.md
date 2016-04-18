# Editor features

typescript.java uses the `JSDT Editor` to support `TypeScript`, `JSX`, (and `JavaScript` with Salsa) by consumming `tsserver` coming from TypeScript bundle.

## Completion

![TypeScript completion](images/TypeScriptCompletion.png)

## Hover

![TypeScript hover](images/TypeScriptHover.png)

## Hyperlink

![TypeScript hyperlink](images/TypeScriptHyperlink.png)

## Code Folding

TypeScript editor content can be folded. For having good performance, the folding strategy doesn't use the TypeScript AST (to fold function, etc) but fold the code according the indentation (like VSCode):

![TypeScript Code Folding](images/TypeScriptCodeFolding.png)

## Formatting

You can format your TypeScript code with `Ctrl+Shift+F` or use the menu `Source/Format`. The formatting behaviour is done by calling `format` command of the tsserver. If you find a bug, with formatting, please check with VSCode if it has the same problem.

## Find References

You can find references (for a method, property, etc) in project with `Ctrl+Shift+G` or use the menu `References/Project`

![Find References In Project](images/TypeScriptFindReferencesInProject.png)

Please note that today it exists a bug when tsserver is not started, search returns none result. Please do `Ctrl+Shift+G` several times by waiting fix for [issue 46](https://github.com/angelozerr/typescript.java/issues/46).

## Mark Occurrences

When you select a variable, method, type, etc, TypeScript editor is able to `mark occurrences`:

![Mark Occurrences](images/TypeScriptMarkOccurrences.png)

Please note that `mark occurrences` is done asynchronously in order to avoid freezing Eclipse. It means that with a big project, the `mark occurrences` doesn't work as long as tsserver is not initialized.  

## Validation

### Properties

typescript.java provides a WTP `TypeScript Validator`:

![WTP Validator](images/TypeScriptValidationWTPProperties.png)

### As you type

By default you can see TypeScript, JavaScript errors when you are typing :

![As you type validation](images/TypeScriptValidationAsYouType.png)

### Problem view

If you need to display errors in the problem view:

![TypeScript Problem View](images/TypeScriptValidationProblemView.png)

you can do that with:

 * at hand with `Validate` contextual menu:
 
 ![Validate menu](images/TypeScriptValidationValidateMenu.png)
 
 * when you save your file by activating `Validation Builder`
 
 ![Validation Builder](images/TypeScriptValidationValidateBuilder.png)
 
Please note that those features are a part of WTP. If you need improvement, please post your issue to eclipse WTP bugzilla.