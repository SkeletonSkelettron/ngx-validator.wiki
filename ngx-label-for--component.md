`<ngx-label-for>` is angular component, which's sole purpose is to display class's property name, which is defined in @Name() decorator.

### Parameters
***

#### model
Instance of a class. `[model]="heroItem"`

#### field
Name of the property for which this component should display name. `[field]="'heroName'"`

### Sample:
***

```html
<form #heroForm="ngForm">
            <ngx-label-for
                [model]="model"
                class="control-label"
                [field]="'heroName'"></ngx-label-for>
            <input
                name="heroName"
                id="heroName"
                [(ngModel)]="model.heroName"
                class="form-control"
                [ngx-validator]="model">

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