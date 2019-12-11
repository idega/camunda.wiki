### Definition
* Property hides field in UI;
* This property can be used in all custom fields;
* The value can be "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-hidden-editor-example.png)
### Code example
```
<camunda:property id="hidden" value="true" />
```