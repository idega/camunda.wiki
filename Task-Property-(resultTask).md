### Definition
* Property defines if current task should be visible as a case resolution task in case viewer;
* This property can be used in all user tasks;
* The value "true", "false" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-result-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random Task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="resultTask" value="true" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```