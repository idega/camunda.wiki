### Definition
A Process describes a sequence or flow of Activities in an organization with the objective of carrying out work. In BPMN a Process is depicted as a graph of Flow Elements, which are a set of Activities, Events, Gateways, and Sequence Flows that define finite execution semantics (see Figure 10.1). Processes can be defined at any level from enterprise-wide Processes to Processes performed by a single person. Low-level Processes can be grouped together to achieve a common business goal.
* Process definition must have:
    * Property "id", which must be unique
    * Property "name", which will be displayed when creating new application
    * Property "isExecutable" should be always "true" for process to work
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/process-editor-example.png)
### Code example
```
...
<bpmn2:process 
   id="random_process" 
   name="Random process" 
   isExecutable="true">
   ...
</bpmn2:process>
...
```

