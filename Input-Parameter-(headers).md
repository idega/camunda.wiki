### Tips
* ePlatform uses Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/)
* ePlatform requires JSON type of content
* This parameter is [mandatory](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/#using-the-generic-api)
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
