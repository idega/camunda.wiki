### Definition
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

