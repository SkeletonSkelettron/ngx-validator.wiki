# This library has **following **class property decorators:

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

## Input parameter types are following:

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

### NoForm()
 This function tells ngx-form-for component not to generate any input for field 

```javascript
export class Hero {

  @NoForm()
  @Name('Hero Id')
  id?: number;

  @Name('Hero Name')
  @Required('field required')
  @Placeholder('placeholder')
  @StringLength({ min: 5, max: 10, error: 'field must be  {0} and max {1} simbols length' })
  // @DataType({ value: DataTypeEnum.Number, error: '' })
  heroName?: string;

  @Name('Hero\'s  email')
  @Required('Email is required')
  @Placeholder('email')
  @Email('Value should be an email')

  email: string;

  @Name('Hero\'s  credit card')
  // @Compare({ field: 'heroName', error: 'field does not match name' })
  @Required('aucilebelia')
  // @Contains({ value: '123', error: 'უნდა შეიცავდეს 123ს' })
  // @CreditCard({ error: 'Value should be a valid credit card number' })
  creditCard: string;

  @Name('Hero\'s  Bank Account')
  // @IBAN({error: 'Value should be a valid IBAN'})
  bankAccount: string;

  @Pattern({ value: /^[0-9]{6}$/, error: 'Value should be a valid phone number' })
  mobile: string;


  @Name('Hero age')
  // @MinValue({ value: 21, error: 'Value should be more than 21' })
  @DataType({ value: DataTypeEnum.Number, error: 'Value should be typeof integer' })
  @ValueRange({min: 1, max: 10, error: '1 dan 10mde'})
  // @Custom({
  //   value: 17, error: 'ბიძინას მოუხან ჩამომთრევი', customFunc: (value: number, hr: Hero) => {
  //     if (hr.email === 'pref.ge1@gmail.com' && hr.heroName === 'ბიძინა') {
  //       return false;
  //     }
  //     return true;
  //   }
  // })
  // @RequiredIf({ field: 'heroName', value: 'ზღარიბი', error: 'სახელი თუ ქვია ზღარიბი, მაშინ აუცილებელია' })
  age: number;

  @Required('Value is required')
  @DataType({ value: DataTypeEnum.Number, error: 'value should be a number' })
  public power: number;

  @RequiredIf({ field: 'heroName', value: 'ზღარიბი', error: 'სახელი თუ ქვია ზღარიბი, მაშინ აუცილებელია' })
  birthdate: Date;

  @ReadOnly()
  public alterEgo?: string;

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
