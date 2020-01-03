### Definition
* Property defines if current task is first to be displayed;
* This property can be used in all user tasks;
* The value must be "true" for initial task
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-task-key-editor-example.png)
### Code example
```
<bpmn2:startEvent 
    id="start_random_application" 
    name="Start">
    <bpmn2:extensionElements>
        <camunda:properties>
            <camunda:property 
                name="startTaskKey" 
                value="random_form" />
        </camunda:properties>
    </bpmn2:extensionElements>
    ...
</bpmn2:startEvent>
```