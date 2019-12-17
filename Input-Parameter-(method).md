### Tips
* [ePlatform](http://idega.is/pages/vorur/eplatform/) can be informed about changes in process instance by using Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/) 
* [ePlatform](http://idega.is/pages/vorur/eplatform/) requires POST type of [HTTP method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST)
* This parameter is [mandatory](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/#using-the-generic-api) when declaring [service task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/connector-method-editor-example.png)
### Code Example
```
<camunda:inputParameter 
    name="method">
    POST
</camunda:inputParameter>
```
