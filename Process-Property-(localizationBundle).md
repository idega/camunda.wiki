### Definition
* Property defines [Apache Maven](https://maven.apache.org/) module which contains user interface localization;
* The value can be name of module
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/process-localization-editor-example.png)
### Code example
```
...
<bpmn2:collaboration id="explosives">
    ...
    <bpmn2:extensionElements>
        <camunda:properties>
            <camunda:property name="localizationBundle" value="com.idega.camunda" />
        </camunda:properties>
    </bpmn2:extensionElements>
    ...
</bpmn2:collaboration>
...
```