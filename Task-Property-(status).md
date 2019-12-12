### Definition
* Property defines what process status will be displayed after submitting task;
* This property can be used in all tasks;
* The value one of known statuses or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
    * "Archived" **(ARCH)**
        * Status indicates that claim/request was moved to archive.
    * "Assigned" **(ASSI)**
        * Status indicates that client claim/request now has responsible person to process it.
    * "Canceled" **(UPPS)**
        * Status indicates that claim/request was canceled by client or responsible person and it will not be processed.
    * "Closed" **(SHUT)**
        * Status should be used when the last task is submitted.
        * Status prevents submitting new tasks of process.
    * "Created" **(CREA)**
        * Status indicates that [initial task](https://github.com/idega/camunda/wiki/Task-Property-(initialTask)) is submitted, but claim/request is not ready for processing.
    * "Data collecting" **(DACO)**
        * Status indicates that responsible person is searching for additional information regarding the claim/request. 
    * "Deleted" **(DELE)** 
        * Status indicates that client claim/request was removed with or without processing it.
    * "Denied" **(AVSL)**
        * Status indicates that client request/claim has been denied. 
    * "Error occurred" **(ERRR)**
    * "Finished" **(FINI)**
        * Status indicates that client request/claim has been processed and client agreed to decision.
    * "Granted" **(BVJD)** 
        * Status indicates that client request/claim has been approved. 
    * "Grouped" **(GROU)**
    * "Inactive" **(TYST)**
    * "In Progess" **(INPR)** 
        * Status indicates that responsible person has started analyzing on claim/request.
    * "Locked" **(LOCK)**
        * Status indicates that client request/claim is not available form further processing. 
    * "Moved" **(FLYT)**
    * "Offered" **(OFFR)**
        * Status indicates that client got resolution offer of request/claim from responsible person.
    * "On Hold" **(HOLD)**
        * Status indicates that client request/claim can not be processed at the moment.
    * "Open" **(UBEH)** 
        * Status should be used when new claim/request is created. 
        * Claim/request is created after [initial task](https://github.com/idega/camunda/wiki/Task-Property-(initialTask)) is submitted.
    * "Pending" **(PEND)**
        * Status indicates that claim/request is waiting for responsible person to be processed.
    * "Placed" **(PLAC)**
    * "Ready" **(KLAR)**
        * Status indicates that claim/request has been processed by responsible person and information is ready for client to review.
    * "Reviewed" **(OMPR)**
        * Status indicates that claim/request was reviewed by responsible person, but the person has not yet decided whether to accept or reject claim/request.
    * "Report" **(REPO)**
    * "Spam" **(SPAM)**
        * Status indicated that claim/request will not be processed because it is filled with wrong information.
    * "Waiting" **(WAIT)** 
        * Status indicates that current process is waiting for user action.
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