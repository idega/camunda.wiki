### Definition
* Property defines type of input/output element the cell will be displayed as;
* This property can be used in table custom field;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-cell-type-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-cell-type-editor-example.png)
### Code example
```
<camunda:property id="cellType" value="text" />
```