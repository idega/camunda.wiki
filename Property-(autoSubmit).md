### Definition
* Property defines form name that should be submitted after submitting current form;
* This property can be used in all tasks;
* The value is a key of form or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-auto-submit-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-auto-submit-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="automatically_submit_task" 
    name="Automatic submission task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="autoSubmit" value="key_of_form_to_submit" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```