### Definition
* Property defines [Apache Maven](https://maven.apache.org/) module which contains user interface localization;
* The value should be name of module
* The value should be declared as process [extension](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#property)
* [ePlatform](http://idega.is/pages/vorur/eplatform/) internationalization extends standard Java SE [internationalization](https://docs.oracle.com/javase/tutorial/i18n/index.html) with support of database and repository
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