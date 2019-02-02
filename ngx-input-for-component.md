`<ngx-input-for>` is angrular component, which creates html input(or other) element and sets it type and validates it  based on property decorator metadata. Setting html input type works if we use @Datatype decorator on class property.  
Currently following types are supported:  

**@DataType({value: DataTypeEnum.Url, error: ''})** will produce `<a>` element, with `[href]="propertyValue"`  

**@DataType({value: DataTypeEnum.ImageUrl, error: ''})** will produce `<img>` element, with `type="password"`  

**@DataType({value: DataTypeEnum.Password, error: ''})** will produce `<input>` element, with `[src]="propertyValue"`  

**@DataType({value: DataTypeEnum.Upload, error: ''})** will produce `<input>` element, with `type="file" `  

**@DataType({value: DataTypeEnum.MultilineText, error: ''})** will produce `<textarea>` element  

In any other cases it will output `<input>` element, with `type="text" `



### Parameters
***


#### model
Instance of a class. `[model]="heroItem"`

### Template driven form sample:
***

```html
<form #heroForm="ngForm">
            <ngx-label-for
                [model]="model"
                class="control-label"
                [field]="'heroName'"></ngx-label-for>
            <ngx-input-for
                [model]="model"
                name="heroName"
                class="form-control"
                [(ngModel)]="model.heroName"></ngx-input-for>
            <ngx-validator-for
                [errors]="heroForm.controls['heroName']?.errors"
                class="text-danger"></ngx-validator-for>

  <input type="submit" value="Save" >
</form>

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

  constructor() { }

  ngOnInit() {
    this.heroItem = new Hero();
  }
}

```

### Reactive form sample:
***

```html
<form [formGroup]="heroForm" class="form-group">
  <ngx-label-for [model]="heroItem" [field]="'heroName'"></ngx-label-for>

  <ngx-input-for [model]="heroItem" formControlName="heroName" ></ngx-input-for>

  <ngx-validator-for [errors]="heroForm.get('heroName').errors"></ngx-validator-for>

  <input type="submit" value="Save" >
</form>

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

In some cases we might want to use our own or third party input components for this custom validation logic to work.  
In this case we can define custom template inside `<ngx-input-for>` component and custom validation logic will work as usual.  
Sample: 

```html
<form #heroForm="ngForm">
  <ngx-label-for [model]="heroItem" [field]="'Position'"></ngx-label-for>

  <ngx-input-for
    [model]="heroItem"
    [(ngModel)]="heroItem.Position"
    name="Position">
      <ng-template
         ngxCustomTemplateFor
         let-model>
            <kendo-dropdownlist
               [(ngModel)]="model.Position"
               name="Position"
               [data]="PositionsList"
               [textField]="'Text'"
               [valueField]="'Text'">
           </kendo-dropdownlist>
     </ng-template>
  </ngx-input-for>

  <ngx-validator-for [errors]="heroForm.controls['Position']?.errors"></ngx-validator-for>

  <input type="submit" value="Save" >
</form>

```