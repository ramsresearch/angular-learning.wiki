## Data Binding

- Communication beteen the View Logic(Business Logic) and Template

## Types of Data Binding

### Output Data (View Logic -> Template)

- String Interpolation - {{ data }}
- Property Binding - [property]="data"

### React to (User) Events (Template -> View Logic)

- Event Binding - (event)="expression"

### Two Way Binding 

- [(ngModel)]="data"
- you need to use **ngModel** to do two way data binding
- to enable ngModel, you need to add **FormsModule** to **imports[]** in the **AppModule** and import it from **@angular/forms**

## String Interpolation

- numbers, strings, expressions and function calls are allowed

## Property Binding

- Property binding doesn't set value to the property in html tag **instead it directly sets the value of the attribute in HTML DOM element**

## Event Binding
- All html events are available to bind. onClick, onMouseEnter, onMouseExit etc.
- When we bind we use the **html event name without 'on'**
```
// we use 'click' not onClick
<button (click)="getNames()">Get Names</button>
```

## $event

- $event can be used with event binding
- it collects evet target, value and other properties when an event gets fired

```
**event.target.value** OR
**(<HTMLInputElement>event.target).value** can be used to get the value of the event
```

## Property and Event Binding

- Property and Event binding can be done on **HTML Elements, Directives, Components**

- HTML Elements - Native Properties(like disabled, innerText,etc) and Events(cick, blur, etc)
- Directives - Custom Properties(ngStyle property of ngStyle directive) and Events
- Components - Custom Properties and Events

