### Definition
* Property defines if current task should be first to be displayed;
* This property can be used in all user tasks;
* The value must be "true" for initial task
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-initial-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random Task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="initialTask" value="true" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```