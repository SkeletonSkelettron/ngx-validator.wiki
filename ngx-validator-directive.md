ngx-validator is a directive, which is binded to html input element and which evaluates input's value by the validations defined in class property decorators.  
Upon binding it should receieve instance of the class as parameter. Also, input's name property must have value of the property name on which it's binded by ngModel.

### Sample:
***

```html
<form #heroForm="ngForm">
  <input name="heroName" [(ngModel)]="heroItem.heroName" [ngx-validator]="heroItem"/>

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