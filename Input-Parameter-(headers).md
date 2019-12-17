### Definition
* 
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/connector-headers-editor-example.png)
### Code Example
```
<camunda:inputParameter 
    name="headers">
    <camunda:map>
        <camunda:entry key="Accept">application/json</camunda:entry>
        <camunda:entry key="Content-Type">application/json</camunda:entry>
    </camunda:map>
</camunda:inputParameter>
```
