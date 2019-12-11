### Definition
* Property defines that field must not be empty;
* This property can be used in all custom fields;
* The value can be "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html);
* Property must be used with [alert](https://github.com/idega/camunda/wiki/Property-(Alert)) property;
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-required-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-required-editor-example.png)
### Code example
```
<camunda:property id="required" value="true" />
```