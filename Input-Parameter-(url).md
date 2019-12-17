### Tips
* [ePlatform](http://idega.is/pages/vorur/eplatform/) can be informed about changes in process instance by using Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/) 
* [ePlatform](http://idega.is/pages/vorur/eplatform/) requires url which point into [ePlatform](http://idega.is/pages/vorur/eplatform/) deployed
* This parameter is [mandatory](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/#using-the-generic-api) when declaring [service task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/)
* Usage of given script is recommended. It allows to get url of [ePlatform](http://idega.is/pages/vorur/eplatform/) during execution time: 
```
var variables = execution.getVariables();
if (variables != null) {
    for (var key in variables) {
        if (key == 'string_connectorURL') {
            var value = variables[key];
            if (value != null && value != '') {
                connectorURL = value;
            }
        }
    }
}

vars = JSON.stringify(vars);
connectorURL;
```
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/connector-url-editor-example.png)
### Code Example
```
<camunda:inputParameter 
    name="url">
    <camunda:script 
        scriptFormat="JavaScript">
        <![CDATA[
            var connectorURL = null;

            var vars = [];

            var variables = execution.getVariables();
            if (variables != null) {
                for (var key in variables) {
                    if (key == 'string_connectorURL') {
                        var value = variables[key];
                        if (value != null && value != '') {
                            connectorURL = value;
                        }
                    }
                }
            }

            vars = JSON.stringify(vars);
            connectorURL;
        ]]>
    </camunda:script>
</camunda:inputParameter>
```
