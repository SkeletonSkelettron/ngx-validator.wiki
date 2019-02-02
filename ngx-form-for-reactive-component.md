`<ngx-form-for-reactive>` is angular component, which generates form from class instance.  
It has following parameters:  

### Parameters
***

#### model
Instance of a class. `[model]="heroItem"`

#### autoComplete
Specifies if autocomplete is active in form. `[autocomplete]="off"`  
Defult is 'on'

#### cssClasses
Css classes for generated control. `[cssClasses]="cssClassesObj"` where cssClassesObj is type of 
```javascript
interface CssInputModel {
    group: string;
    label: string;
    input: string;
    error: string;
}
```
### autoComplete
Sets autocomplete 'off' or 'on' of the form. Default vaule 'on'

This component generates inputs for object's that properties, which have decorators defined. Then it checks if they have corresponding object in formgroup object and if it finds, then input is generated for this specific field.

#### submitForm
it is @Output parameter EventEmitter and will fire form submit `(submitForm)="submitValue($event)"`  
$event here will output object of Hero class in this case.  

### Sample:
***

```html
<ngx-form-for-reactive
    [model]="heroItem"
    [autoComplete]="'off'"
    [formGroup]="heroForm"
    (submitForm)="submitValue($event)"></ngx-form-for-reactive>
```

```javascript
import { Component, OnInit } from '@angular/core';
import { Hero } from '../hero';

@Component({
  selector: 'app-hero',
  templateUrl: './hero.component.html',
  styleUrls: ['./hero.component.css']
})
export class HeroComponent implements OnInit {

  heroItem: Hero;

  heroForm = this.fb.group({
    heroName: [''],
    age: [''],
    email: ['']
  });
  constructor(private fb: FormBuilder) { }

  ngOnInit() {
    this.heroItem = new Hero();
  }
}

```

### Custom template support
***

This component can also support custom templates for specified fields:  
```html
<ngx-form-for
    [model]="model"
    (submitForm)="submitValue($event)">

    <ng-template
        ngxCustomTemplateFor="power"
        let-data>
        <kendo-dropdownlist
            [data]="listItems"
            [textField]="'text'"
            [valueField]="'value'"
            name="power"
            [(ngModel)]="data.model.power">
        </kendo-dropdownlist>
        <ngx-validator-for [errors]="data.form.controls['power'].errors"></ngx-validator-for>

    </ng-template>

    <ng-template
        ngxCustomTemplateFor="age"
        let-data>
        <h4>{{data.model.age}}</h4>
    </ng-template>

</ngx-form-for>
```