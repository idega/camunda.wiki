### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing input of checkbox
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "checkbox"
### Supported properties
* [alert](https://github.com/idega/camunda/wiki/Property-(alert))
* [comment](https://github.com/idega/camunda/wiki/Property-(comment))
* [default](https://github.com/idega/camunda/wiki/Property-(default))
* [hidden](https://github.com/idega/camunda/wiki/Property-(hidden))
* [inner](https://github.com/idega/camunda/wiki/Property-(inner))
* [readonly](https://github.com/idega/camunda/wiki/Property-(readonly))
* [required](https://github.com/idega/camunda/wiki/Property-(required))
* [styleClass](https://github.com/idega/camunda/wiki/Property-(styleClass))
* [trailing](https://github.com/idega/camunda/wiki/Property-(trailing))
* [type](https://github.com/idega/camunda/wiki/Property-(type))
* [variables](https://github.com/idega/camunda/wiki/Property-(variables))
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-checkbox-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-checkbox-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_ventilationType" 
    label="Activity" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="checkbox" />
        <camunda:property 
            id="option" 
            value="pedicure" 
            name="pedicure" />
        <camunda:property 
            id="option" 
            value="acupuncture" 
            name="acupuncture" />
        <camunda:property 
            id="option" 
            value="piercing" 
            name="piercing" />
        <camunda:property 
            id="option" 
            value="tattoo" 
            name="tattoo" />
        <camunda:property 
            id="option" 
            value="other" 
            name="other" 
            variables="string_ventilationType_other"/>
    </camunda:properties>
</camunda:formField>
```