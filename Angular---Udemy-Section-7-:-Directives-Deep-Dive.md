## Attribute Vs Structural directives

### Attribute Directives

- Looks like normal HTML Attribute (possibly with attribute/data binding)
- Only affect/change the element they are added to

### Structural Directives

- Looks like a normal HTML attribute but having a leading * 
- Affext the whole area in the DOM (elements gets added/removed)

## Only one structural directive is allowed in a element

```
// valid one with just one structural directive
<div *ngFor="let item of items">{{item}}</div>

// invalid because there are two structural directive( *ngFor and *ngIf)
<div *ngFor="let item of items" *ngIf="showItems">{{item}}</div>

```
