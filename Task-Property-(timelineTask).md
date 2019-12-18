### Definition
* Property allows to add task to timeline in cases view;
* This property can be used in all user tasks;
* The value should number of order to be placed in timeline
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-timeline-editor-example.png)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-timeline-ui-example.png)
### Code example
```
<camunda:property id="timelineTask" value="3" />
```