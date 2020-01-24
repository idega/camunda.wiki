## Main check-points to make sure process is correctly designed
1. Draw your business model as a BPMN model.
2. We advise to create a [server task](https://github.com/idega/camunda/wiki/Server-Task) for each human task.
3. We advise to use handler bean "defaultHandlerForServiceTask" as a server task via [Connector](https://github.com/idega/camunda/wiki/Connector-Handler). It will enable:
* Change status
* Create case log
* Send email
* Provide localised message
* And more
4. Make sure [initial form](https://github.com/idega/camunda/wiki/Task-Property-(startTaskKey)) for process' start event is declared.
5. Make sure [roles](https://github.com/idega/camunda/wiki/Task-Property-(role)) are defined for each human task, i.e. which roles can write and read.
6. Make sure [status](https://github.com/idega/camunda/wiki/Task-Property-(status)) changes for [timeline](https://github.com/idega/camunda/wiki/Task-Property-(timelineTask)) are declared if case's status must change after executing task.