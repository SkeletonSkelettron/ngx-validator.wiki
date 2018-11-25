## This library has following class property decorators:

1. DataType(param: ParamInputModel)
2. CreditCard(param: ParamInputModel)
3. Contains(param: ParamInputModel)
4. Compare(param: ParamInputModel)
5. Name(param:  string)
6. Required(param:  string)
7. RequiredIf(param: ParamInputModel)
8. Pattern(param: ParamInputModel)
9. MinValue(param: ParamInputModel)
10. MaxValue(param: ParamInputModel)
11. NotContains(param: ParamInputModel)
12. StringLength(param: RangeInputModel)
13. Email(param: string)
14. Range(param: RangeInputModel)
15. Custom(param: ParamInputModel)
16. NoForm()
17. ReadOnly()

### Input parameter types are following:

```javascript
export interface ParamInputModel {
    value?: any;
    field?: string;
    error: string;
    customValue?: any;
    customFunc?: (propertyValue: any, dataModel?: any) => boolean;
}

export interface RangeInputModel {
    min?: number | Date;
    max?: number | Date;
    error: string;
}

export enum DataTypeEnum {
    Int,
    Number,
    MultilineText,
    Url,
    ImageUrl,
    Password,
    Hexadecimal,
    Date,
    Array,
    Upload
}
```

## Usage 

Suppose, we have following class 

```javascript
class Hero {

  id?: number;
  heroName?: string;
  email: string;
  creditCard: string;
  bankAccount: string;
  mobile: string;
  age: number;
  power: number;
  birthdate: Date;
  alterEgo?: string;

  constructor() {
    this.age = 33;
    this.id = 0;
    this.alterEgo = '';
    this.bankAccount = '';
    this.creditCard = '';
    this.email = 'pref.ge1@gmail.com';
    this.heroName = '';
    this.mobile = '';
    this.power = 2;
    this.birthdate = null;
  }

}
```
### DataType
used by directive `ngx-validator` and components: `<ngx-input-for>` and `<ngx-form-for>`
evaluates input's value and generates error if entered value is not number
```javascript
  @DataType({value: DataTypeEnum.Number, error: 'Value should be number'})
  age: number;
```

### CreditCard
```javascript
  @CreditCard({ error: 'Value should be a valid credit card number' })
  creditCard: string;
```

### Contains
```javascript
```

### Compare
```javascript
```

### Name
```javascript
```

### Required
```javascript
```

### RequiredIf
```javascript
```

### Pattern
```javascript
```

### MinValue
```javascript
```

### MaxValue
```javascript
```

### NotContains
```javascript
```

### StringLength
```javascript
```

### Email
```javascript
```

### Range
```javascript
```

### Custom
```javascript
```

### NoForm
```javascript
```

### ReadOnly
```javascript
```
