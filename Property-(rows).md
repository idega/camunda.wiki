### Definition
* Property defines amount of rows in table;
* This property can be used in table custom field;
* The value can be number or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-rows-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-rows-editor-example.png)
### Code example
```
<camunda:property id="rows" value="2" />
```