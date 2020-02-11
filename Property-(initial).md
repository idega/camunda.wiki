### Definition
* Property defines initial field value
* This value is initialized only once
* This property can be used in all custom fields
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-initial-editor-example.png)
### Code example
```
<camunda:property id="initial" value="123456789" />
```