This library has following class property decorators:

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

input parameter types are following:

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
