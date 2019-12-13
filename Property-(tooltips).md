### Definition
* Property defines additional explanations of headers;
* This property can be used in table custom field;
* The value can be simple text spitted by "|" symbol or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-tooltips-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-tooltips-editor-example.png)
### Code example
```
<camunda:property id="tooltips" value="|According to Waste Ordinance (2011: 927)" />
```