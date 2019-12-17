### Tips
* [ePlatform](http://idega.is/pages/vorur/eplatform/) can be informed about changes in process instance by using Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/) 
* [ePlatform](http://idega.is/pages/vorur/eplatform/) requires that payload would have these fields:
    * Process Definition ID
    * Process Instance ID
    * Task ID
    * [Handler Bean Name](https://github.com/idega/camunda/wiki/Connector-Handler)
    * Variables
* This parameter is [mandatory](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/#using-the-generic-api) when declaring [service task](https://docs.camunda.org/manual/7.7/reference/bpmn20/tasks/service-task/)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/connector-payload-editor-example.png)
### Code Example
```
<camunda:inputParameter 
    name="payload">
    <camunda:script 
        scriptFormat="JavaScript">
        <![CDATA[
            var procDefId = execution.getProcessDefinitionId();
            var procInstId = execution.getProcessInstanceId();
            var taskId = execution.getActivity().getId();
            var vars = [];

            var variables = execution.getVariables();
            if (variables != null) {
                for (var key in variables) {
                    var value = variables[key];
                    vars.push({name: key, value: value});
                }
            }

            vars = JSON.stringify(vars);
            '{"procDefId":"' + procDefId + '","procInstId":"' + procInstId + '","taskId":"' + taskId + '","handlerBean":"taskProcessingHandler","variables":' + vars + '}';
        ]]>
    </camunda:script>
</camunda:inputParameter>
```
