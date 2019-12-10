### Definition
* Property defines message which will be displayed when validation error occurs;
* This property can be used in all custom fields;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-alert-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-alert-editor-example.png)
### Code example
```
<camunda:property id="alert" value="Required information" />
```