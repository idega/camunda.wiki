### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing table of inputs;
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "table";
### Supported properties:
* [alert](https://github.com/idega/camunda/wiki/Property-(alert))
* [cell](https://github.com/idega/camunda/wiki/Property-(cell))
* [cellType](https://github.com/idega/camunda/wiki/Property-(cellType))
* [columns](https://github.com/idega/camunda/wiki/Property-(columns))
* [comment](https://github.com/idega/camunda/wiki/Property-(comment))
* [headers](https://github.com/idega/camunda/wiki/Property-(headers))
* [hidden](https://github.com/idega/camunda/wiki/Property-(hidden))
* [indexes](https://github.com/idega/camunda/wiki/Property-(indexes))
* [inner](https://github.com/idega/camunda/wiki/Property-(inner))
* [readonly](https://github.com/idega/camunda/wiki/Property-(readonly))
* [required](https://github.com/idega/camunda/wiki/Property-(required))
* [rows](https://github.com/idega/camunda/wiki/Property-(rows))
* [styleClass](https://github.com/idega/camunda/wiki/Property-(styleClass))
* [tooltips](https://github.com/idega/camunda/wiki/Property-(tooltips))
* [trailing](https://github.com/idega/camunda/wiki/Property-(trailing))
* [type](https://github.com/idega/camunda/wiki/Property-(type))
* [variable](https://github.com/idega/camunda/wiki/Property-(variable))       
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-table-ui-example.png)
### Code example
```
<camunda:formField 
    id="string_flammable_goods_types_table" 
    label="Other information" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="table" />
        <camunda:property 
            id="alert" 
            value="Please provide data" />
        <camunda:property 
            id="cellType" 
            value="text" />
        <camunda:property 
            id="summary" 
            value="Type of explosive" />
        <camunda:property 
            id="headers" 
            value="Risk group and co-handling group|Maximum amount(in storage)" />
        <camunda:property 
            id="indexes" 
            value="Explosive substance|Detonator|Detonating fuse" />
        <camunda:property 
            id="tooltips" 
            value=" For information about risk groups and co-handling groups, se information link at the top of the page (in Swedish).|-" />
        <camunda:property 
            id="rows" 
            value="3" />
        <camunda:property 
            id="columns" 
            value="2" />
        <camunda:property 
            id="required" 
            value="true" />
    </camunda:properties>
</camunda:formField>
```