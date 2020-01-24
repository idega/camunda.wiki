## Main check-points to make sure process is correctly designed
1. Draw your business model as a BPMN model.
2. We advise to create [server task](https://github.com/idega/camunda/wiki/Server-Task) for each human task.
3. Make sure [roles](https://github.com/idega/camunda/wiki/Task-Property-(role)) are defined for each human task, i.e. which roles can write and read.
4. Make sure [status](https://github.com/idega/camunda/wiki/Task-Property-(status)) change for [timeline](https://github.com/idega/camunda/wiki/Task-Property-(timelineTask)) is declared in case case's status must change after executing task.