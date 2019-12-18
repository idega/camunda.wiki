### Definition
* Property show additional information about task;
* This property can be used in all user tasks;
* The value can be "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-help-text-editor-example.png)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-help-text-ui-example.png)
### Code example
```
<camunda:property id="helpText" value="true" />
```