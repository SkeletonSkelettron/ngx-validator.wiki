`<ngx-input-for>` is angrular component, which creates html input(or other) element and sets it type and validates it  based on property decorator metadata. Setting html input type works if we use @Datatype decorator on class property.  
Currently following types are supported:  

**@DataType({value: DataTypeEnum.Url, error: ''})** will produce `<a>` element, with `[href]="propertyValue"`  

**@DataType({value: DataTypeEnum.ImageUrl, error: ''})** will produce `<img>` element, with `type="password"`  

**@DataType({value: DataTypeEnum.Password, error: ''})** will produce `<input>` element, with `[src]="propertyValue"`  

**@DataType({value: DataTypeEnum.Upload, error: ''})** will produce `<input>` element, with `type="file" `  

**@DataType({value: DataTypeEnum.MultilineText, error: ''})** will produce `<textarea>` element  


It has following parameters:

#### model
Instance of a class. `[model]="heroItem"`

#### field
Name of the property for which this component should display name. `[field]="'heroName'"`

#### inputClass
Css class for this component. `[inputClass]="'form-control input-sm'"`.  
Default value is 'form-control'.  

Sample usage:


```html
<form #heroForm="ngForm">
  <ngx-label-for [model]="heroItem" [field]="'heroName'"></ngx-label-for>

  <ngx-input-for [model]="heroItem" name="heroName" [(ngModel)]="heroItem.heroName"></ngx-input-for>

  <ngx-validator-for [errors]="heroForm.controls['heroName']?.errors"></ngx-validator-for>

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