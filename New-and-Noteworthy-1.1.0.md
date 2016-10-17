# New and Noteworthy 1.1.0

Here's a list of the most noteworthy things in the typescript.java `1.1.0` release which is available for download since ?. You can see [issues for 1.1.0](https://github.com/angelozerr/typescript.java/milestones/1.1.0) 

## TypeScript 2.0.3

[TypeScript 2.0.3](https://github.com/Microsoft/TypeScript/releases/tag/v2.0.3) is available as embed TypeScript. To use it, go to the project preferences `TypeScript / Server`:

![Use TypeScript 2 As Server](images/UseTypeScript2AsServer.png)

Don't forget to to the same thing for compiler with project preferences `TypeScript / Compiler`.

If you have installed an old version of typescript.java, you must change this preference with 2.0.3 otherwise TypeScript used for server and compiler will be 1.8.10.

## JSX Editor

Provides a [JSX Editor](JSX-Editor-Features) with JSX syntax coloration:

![JSX Editor](images/JSXEditor.png)

## TypeScript Editor

### Syntax coloration

Syntax coloration for:

 * `ES7 Decorators` with gray color.
 * `TypeScript keywords`.

![TypeScript Syntax Color For KeyWords And Decorator](images/TypeScriptSyntaxColorForKeyWordsAndDecorator.png)

### Import Folding

![Import Folding](images/TypeScriptCodeFoldingImport.png)

### Template (Snippet)

Templates are now available:

 * for TypeScript:

![TypeScript Template](images/TypeScriptTemplateSnippetDemo.gif)
 
  * for [Reactjs](https://facebook.github.io/react/). It is based on [VS Code Reactjs snippets](https://github.com/xabikos/vscode-react).
  
![React Template](images/ReactTemplateSnippetDemo.gif)  

## TypeScript Outline

### Link With Editor

`Link With Editor` (which is available by default) gives the capability to synchronize the cursor of the active TypeScript editor with the outline to select the well tree item:

![TypeScript Outline Link With Editor](images/TypeScriptOutlineLinkWithEditor.png)

### Collapse All

`Collapse All` action gives the capability to collapse all the tree of the outline:

![TypeScript Outline Collapse All](images/TypeScriptOutlineCollapseAll.png)

## TSConfig Editor

[TSConfig Editor](TSConfig-Editor-Features) was improved to provide several pages to manage tsconfig.json options with UI:

 * `Overview` page
 
![Overview page](images/TSConfigEditorOverviewPage.png)
 
 * `Files` page
 
![Files page](images/TSConfigEditorFilesPage.png)

 * `Output` page
 
![Output page](images/TSConfigEditorOutputPage.png)

 * `Source` page
 
![Source page](images/TSConfigEditorSourcePage.png)

## TypeScript Resources

[TypeScript Resources](Project-Explorer#typescript-resources) display the version of TypeScript used to consume `tsc` and `tsserver` which is [configured](Configuration#configure-typescript):

![TypeScript Resources Version](images/TypeScriptResourcesVersion.png)

## Launch

UI launch for tsc:

![TypeScriptCompile UI Launch](images/TypeScriptCompileUILaunch.png)