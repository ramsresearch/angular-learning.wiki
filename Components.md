### Components
- Every app has at least one component, the **root** component
- Root connects a component hierarchy to DOM
- A component has view logic, html and styles
- **@Component()** decorator links view logic, with html ans styles

#### Templates, directives and data binding
- A Template combines HTML with angular markup that can add/remove/modify HTML elements
- **Template directives** provide program logic, and **binding markup** connects data to DOM
-Types of data-binding: **Event Binding**, **Property Binding** and **Two way Binding**
- Template can use **pipes**

## Component Selectors
- A component selector can be a tag, attribute, class

```
@Component({selector:'app-server',...}) - tag
@Component({selector:'[app-server]',...}) - attribute
@Component({selector:'.app-server',...}) - class

Usage:

<app-server></app-server> -- tag
<div app-server></div> -- attribute
<div class='app-server'></div> -- class

```


