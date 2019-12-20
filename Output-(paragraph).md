### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing paragraph
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "paragraph"
### Supported properties
* [comment](https://github.com/idega/camunda/wiki/Property-(comment))
* [default](https://github.com/idega/camunda/wiki/Property-(default))
* [hidden](https://github.com/idega/camunda/wiki/Property-(hidden))
* [inner](https://github.com/idega/camunda/wiki/Property-(inner))
* [styleClass](https://github.com/idega/camunda/wiki/Property-(styleClass))
* [trailing](https://github.com/idega/camunda/wiki/Property-(trailing))
* [type](https://github.com/idega/camunda/wiki/Property-(type))
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/output-paragraph-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![example](https://github.com/idega/camunda/blob/master/docs/images/output-paragraph-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_attention_header" 
    label="Information" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="paragraph" />
        <camunda:property 
            id="default" 
            value="In case of spillage / leakage, it may be necessary to contact the emergency service via 112 and the Environmental Office at 0157-43 00 00" />
    </camunda:properties>
</camunda:formField>
```