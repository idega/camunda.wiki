### Definition
* A [Service Task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/) is a Task that uses some sort of service, which could be a Web service or an automated application.
* A [Service Task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/) object shares the same shape as the Task, which is a rectangle that has rounded corners. However, there is a graphical marker in the upper left corner of the shape that indicates that the Task is a Service Task 
* ePlatform uses [connector](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#connector) extension in [Service Tasks](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/service-task-editor-example.png)
### Code Example
```
<bpmn2:serviceTask 
    id="random_task" 
    name="Random task">
    ...
</bpmn2:serviceTask>
```