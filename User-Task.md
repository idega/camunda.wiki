### Definition
* A [User Task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/user-task/) is a typical “workflow” Task where a human performer performs the Task with the assistance of a software application and is scheduled through a task list manager of some sort.
* A [User Task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/user-task/) is a rounded corner rectangle that MUST be drawn with a single thin line and includes a human figure marker that distinguishes the shape from other Task types
* [ePlatform](http://idega.is/pages/vorur/eplatform/) has [form extensions](https://github.com/idega/camunda/wiki/Forms) of [User Task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/user-task/) 
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/user-task-editor-example.png)
### Code Example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random task" 
    camunda:formKey="random_form">
    ...
</bpmn2:userTask>
```