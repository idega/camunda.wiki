### Tips
* Camunda provides possibility to inform [ePlatform](http://idega.is/pages/vorur/eplatform/) when changes are made on process instance via Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector)
* [ePlatform](http://idega.is/pages/vorur/eplatform/) requires connector id to be set to `<camunda:connectorId>http-connector</camunda:connectorId>`
* [ePlatform](http://idega.is/pages/vorur/eplatform/) requires these input parameters to be defined:
    * [Headers](https://github.com/idega/camunda/wiki/Input-Parameter-(headers))
    * [Method](https://github.com/idega/camunda/wiki/Input-Parameter-(method))
    * [Payload](https://github.com/idega/camunda/wiki/Input-Parameter-(payload))
        * [Handler](https://github.com/idega/camunda/wiki/Connector-Handler)
    * [URL](https://github.com/idega/camunda/wiki/Input-Parameter-(url))

### Code Example
```
<bpmn2:serviceTask 
    id="status_open" 
    name="Open">
    <bpmn2:extensionElements>
        <camunda:connector>
            <camunda:inputOutput>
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
                <camunda:inputParameter name="method">POST</camunda:inputParameter>
                <camunda:inputParameter 
                    name="headers">
                    <camunda:map>
                        <camunda:entry key="Accept">application/json</camunda:entry>
                        <camunda:entry key="Content-Type">application/json</camunda:entry>
                    </camunda:map>
                </camunda:inputParameter>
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
            </camunda:inputOutput>
            <camunda:connectorId>http-connector</camunda:connectorId>
        </camunda:connector>
    </bpmn2:extensionElements>
    <bpmn2:incoming>...</bpmn2:incoming>
    <bpmn2:outgoing>...</bpmn2:outgoing>
</bpmn2:serviceTask>
```