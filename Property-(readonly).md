### Definition
* Property defines that field is not writable;
* This property can be used in all custom fields;
* The value can be "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-readonly-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-readonly-editor-example.png)
### Code example
```
<camunda:property id="readonly" value="true" />
```