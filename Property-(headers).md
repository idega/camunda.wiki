### Definition
* Property defines headers of table;
* This property can be used in table custom field;
* The value can be simple text spitted by "|" symbol or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-headers-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-headers-editor-example.png)
### Code example
```
<camunda:property id="headers" value="Risk group and co-handling group|Maximum amount (in storage)" />
```