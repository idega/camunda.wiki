### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing input of radio boxes
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "radio"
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
![example](https://github.com/idega/camunda/blob/master/docs/images/input-radio-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-radio-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_water_protection_area" 
    label="The cistern is located within the water protection area" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="radio" />
        <camunda:property 
            id="option" 
            value="yes" 
            name="Yes" />
        <camunda:property 
            id="option" 
            value="no" 
            name="No" />
        <camunda:property 
            id="option" 
            value="undecided" 
            name="Do not know" />
    </camunda:properties>
</camunda:formField>
```