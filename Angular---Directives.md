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
**<ng-template #statusNotEnabled>
<p>Status is not enabled.</p>
</ng-tempalate>**
```

