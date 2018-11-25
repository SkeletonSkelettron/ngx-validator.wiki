`<ngx-input-for>` is angrular component, which creates html input(or other) element and sets it type and validates it  based on property decorator metadata. Setting html input type works if we use @Datatype decorator on class property.  
Currently following types are supported:  

@DataType({value: DataTypeEnum.Url, error: ''}) will produce `<a>` element, with `[href]="propertyValue"`  

@DataType({value: DataTypeEnum.ImageUrl, error: ''}) will produce `<img>` element, with `type="password"`  

@DataType({value: DataTypeEnum.Password, error: ''}) will produce `<input>` element, with `[src]="propertyValue"`  

@DataType({value: DataTypeEnum.Upload, error: ''}) will produce `<input>` element, with `type="file" `  

@DataType({value: DataTypeEnum.MultilineText, error: ''}) will produce `<textarea>` element  


It has following parameters:

#### model
Instance of a class. `[model]="heroItem"`

#### field
Name of the property for which this component should display name. `[field]="'heroName'"`

#### inputClass
Css class for this component. `[labelClass]="'form-control input-sm'"`.  
Default value is 'form-control'.