### Definition
* Property defines form name that should be opened after submitting current form;
* This property can be used in all user tasks;
* The value is form key or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-open-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random Task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="openTask" value="key_of_form_to_submit" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```