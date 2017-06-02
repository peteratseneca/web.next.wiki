## Getting started with Angular

Three core concepts:
1. Components  
2. Dependency injection  
3. Bindings

<br>

### Component

A component controls a user interface or user interaction item in an application:  
* UI element
* Screen
* Route

An app has, or builds, a component *tree*.  

A component is defined by source code files:
* component-name.ts - TypeScript / JavaScript
* component-name.html - markup and code expressions

<br>

#### component-name.ts structure

Component structure:
* import statements
* component metadata directive
* component source code

Component metadata directive...  
Format is: @Component({object})  
Object has some key-value pairs  
selector: name of custom HTML element that this component controls  
directives

[Component](https://angular.io/docs/ts/latest/guide/glossary.html#!#component) - App class responsible for exposing data to a view, and handling the view's display and user interaction logic. (Is the "controller" role in the pure MVC pattern (and not the ASP.NET MVC pattern).)

[Template](https://angular.io/docs/ts/latest/guide/glossary.html#!#template) - Some HTML for a view, guided (controlled) most often by a component. 

[View](https://angular.io/docs/ts/latest/guide/glossary.html#!#view) - A portion of the screen, displays content, responds to user interaction. The term "view" is often used as a synonym to "component". 

More info about a view: Often contains other views. A view may be loaded/unloaded by navigation, under the control of a router. 

[Directive]() - Most fundamental feature. Associated with an HTML element or attribute. Responsible for creating, updating, interacting with an HTML element in the browser DOM.

More info about a directive: Can be one of three kinds:
* component directive - Combines an HTML template with logic/code (in a class) to render a view, which ends up as a "component". Building block of an app. Most common.
* attribute directive - Listen to and modify other HTML elements etc. 
* structural directive - Render and modify HTML layout. 

[Decorator]() - An ES2016 function syntax to define metadata for a class, its members, and function arguments. Add just above, or to the left, of the item. 

[Router]() - View navigation, which causes view replacement (destruction, creation). Configure routing for a component by using `RouterConfig`. 

<br>

#### Defining input and output properties

Component decorator or property decorator (?).  

These are the public API of a component.  

In the ts file, inside the class declaration:  
@Input() var-name: var-type;  
@Output() var-name: var-type; // typicall for event emitters  

In the html file, inside the custom HTML element:  
Can **set** input property with [var-name]  
Can **subscribe** to output proerty using event bindings, with (var-name)


<br>

### Resources, references

[The Core Concepts of Angular](https://vsavkin.com/the-core-concepts-of-angular-2-c3d6cbe04d04) - Victor Savkin, the author, was on the Angular core team at Google, and built the dependency injection, change detection, forms, and router modules.  

