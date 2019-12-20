### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing header
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "subtitle"
### Supported properties
* [alert](https://github.com/idega/camunda/wiki/Property-(alert))
* [comment](https://github.com/idega/camunda/wiki/Property-(comment))
* [default](https://github.com/idega/camunda/wiki/Property-(default))
* [hidden](https://github.com/idega/camunda/wiki/Property-(hidden))
* [inner](https://github.com/idega/camunda/wiki/Property-(inner))
* [styleClass](https://github.com/idega/camunda/wiki/Property-(styleClass))
* [trailing](https://github.com/idega/camunda/wiki/Property-(trailing))
* [type](https://github.com/idega/camunda/wiki/Property-(type))
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/output-subtitle-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![example](https://github.com/idega/camunda/blob/master/docs/images/output-subtitle-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_subtitle" 
    label="Subtitle" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="subtitle" />
    </camunda:properties>
</camunda:formField>
```