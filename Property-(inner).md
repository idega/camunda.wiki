### Definition
* Property defines field as invisible, but can be used as extension of other field;
* The value can be "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example (input explaining "other" option)
![example](https://github.com/idega/camunda/blob/master/docs/images/property-inner-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-inner-editor-example.png)
### Code example
```
<camunda:property id="inner" value="true" />
```