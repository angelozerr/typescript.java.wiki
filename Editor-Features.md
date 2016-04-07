# Editor features

typescript.java uses the `JSDT Editor` to support `TypeScript`, `JSX`, (and `JavaScript` with Salsa) by consumming `tsserver` coming from TypeScript bundle.

## Completion

![TypeScript completion](images/TypeScriptCompletion.png)

## Hover

![TypeScript hover](images/TypeScriptHover.png)

## Hyperlink

![TypeScript hyperlink](images/TypeScriptHyperlink.png)

## Code Folding

Code is folded by using indentation (like VSCode)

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