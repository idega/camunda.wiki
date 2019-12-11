### Definition
[Camunda framework](https://docs.camunda.org/manual/7.7/) provides possibility to create user interface by using [Camunda extension elements](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/). [ePlatform](http://idega.is/pages/vorur/eplatform/?iw_language=en) extends these possibilities even further with additional input/output [form fields](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield). 

* [Form fields](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) are listed in "[Visual Elements](https://github.com/idega/camunda/wiki/Visual-Elements)" section. 
* [Form fields](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) can be customized with additional properties defined in "[Properties](https://github.com/idega/camunda/wiki/Properties)" section.

### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-variable-editor-example.png)

### Code example
```
<bpmn2:userTask 
    id="submit_application" 
    name="Submit application" 
    camunda:formKey="application_form">
    <bpmn2:extensionElements>
        <camunda:formData>
            <camunda:formField 
                id="string_caseIdentifier" 
                label="Case number" 
                type="string">
            </camunda:formField>
            <camunda:formField 
                id="string_caseDescription" 
                label="Case number" 
                type="string">
            </camunda:formField>
        </camunda:formData>
    </bpmn2:extensionElements>
</bpmn2:userTask>
```