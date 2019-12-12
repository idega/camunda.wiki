### Definition
* Property defines what process status will be displayed after submitting task;
* This property can be used in all tasks;
* The value one of known statuses or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
    * "Closed" **(SHUT)**
    * "Created" **(CREA)**
    * "Deleted" **(DELE)**
    * "Denied" **(AVSL)**
    * "Error occurred" **(ERRR)**
    * "Finished" **(FINI)**
    * "Granted" **(BVJD)**
    * "Inactive" **(TYST)**
    * "Moved" **(FLYT)**
    * "Open" **(UBEH)** is usually the first state used
    * "Pending" **(PEND)**
    * "Placed" **(PLAC)**
    * "Reviewed" **(OMPR)**
    * "Report" **(REPO)**
    * "Waiting" **(WAIT)**
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-status-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random Task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="statusAfter" value="RECE" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```