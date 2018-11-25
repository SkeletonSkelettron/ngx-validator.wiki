`ngx-validator-for` is angular component and it's purpose is to display form validation errors.

It has following parameters:

#### errors
error messages to display. `[errors]="errors"`

#### errorClass
Css class for this component. `[errorClass]="'error-class'"`.  
Default value is 'text-danger'  

Sample usage:


```html
<form #heroForm="ngForm">
  <ngx-label-for [model]="heroItem" [field]="'heroName'" [labelClass]="'label-default'"></ngx-label-for>
  <input name="heroName" [(ngModel)]="heroItem.heroName" [ngx-validator]="heroItem"/>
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