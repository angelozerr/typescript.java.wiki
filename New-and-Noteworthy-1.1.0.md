# New and Noteworthy 1.1.0

Here's a list of the most noteworthy things in the typescript.java `1.1.0` release which is available for download since 01/11/2016. You can see [issues for 1.1.0](https://github.com/angelozerr/typescript.java/milestones/1.1.0) 

## TypeScript 2.0.6

[TypeScript 2.0.6](https://github.com/Microsoft/TypeScript/releases/tag/v2.0.6) is available as embed TypeScript. To use it, go to the project preferences `TypeScript / Runtime`:

![Choose TypeScript Version](images/ChooseTypeScriptVersion.png)

You can access to this preference too with the tsconfig.json editor. The compiler section gives you the capability to **see and choose** your `TypeScript version` and `nodejs` executable:

![Change TypeScript version](images/TSConfigEditorChangeTypeScriptVersion.png)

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

### Outline as Tree

The `TypeScript Outline` is filled with `navbar` tsserver command:

![Outline with navbar](images/TypeScriptOutlineWithTSOld.png)

`TypeScript 2.0.6` provides a new `navtree` command which gives the capability to display TypeScript items as tree. If you consume `TypeScript 2.0.6`, the Outline will be filled like this:

![Outline with navtree](images/TypeScriptOutlineWithTS2.0.6.png)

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