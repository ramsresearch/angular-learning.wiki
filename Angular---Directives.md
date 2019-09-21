## Directives

- Directives are instructions for Angular in DOM
- Components are directives with template
- There are many directives without templates

## Simple *ngIf

```
<div *ngIf="statusEnabled">Status Enabled</div>
```

## *ngIf with Else

```
<div *ngIf="statusEnabled; **else statusNotEnabled**">Status Enabled</div>
<ng-template #statusNotEnabled>
<p>Status is not enabled.</p>
</ng-tempalate>
```

## Attribute Directives

- Unlike structural directives, attribute directives don't add/remove elements to DOM. They only change properties of the element.

## ngStyle Directive

```
<p [ngStyle]="{backgroundColor:getColor()}">Welcome to the World!</p>

// getColor() - dynamically gets color from view logic

```

- **[ngStyle] - ngStyle is a attribute directive. It has a property named 'ngStyle' so here we are binding to the propety 'ngStyle' of 'ngStyle' attribute directive**.

## ngClass

- Adds or removes 'class' to elements based on **condition**

```
<p [ngClass]="{showMessage: messageCount > 0}">You received a message</p>

// 'showMessage' class is added to the emelement if the messageCount > 0
```

## ngFor

```
<p *ngFor="let server of servers">server {{server.serverId}}</p>
```

### Access the 'Index' of *ngFor

- **index** is used to access the index of the ngFor

```
<p *ngFor="let server of servers; let i = index">server {{server.serverId}} is at {{i}} position</p>
```