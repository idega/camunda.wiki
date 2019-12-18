### Definition
* Property defines that certain variable which represents file which contents should be displayed in separate frame
* This property can be used in user tasks;
* The value should be variable name to display
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-file-viewer-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-file-viewer-editor-example.png)
### Code example
```
<camunda:property id="fileViewer" value="files_random_attachment" />
```