### Definition
* Property adds possibility to have custom type cells in table. 
    * Attribute "row" identifies row of cell to be changed;
    * Attribute "column" identifies column of cell to be changed;
    * Attribute "variables" allows to define [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) which should be included;
* This property can be used in table custom field;
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-cell-ui-example.png)
### Code example
```
<camunda:property 
    id="cell" 
    value="" 
    row="1" 
    column="2" 
    variables="string_attraction_selection"/>
<camunda:property 
    id="cell" 
    value="" 
    row="1" 
    column="3" 
    variables="string_depth_level"/>
```