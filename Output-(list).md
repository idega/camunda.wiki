### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) representing static list of items;
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "list";
### Supported properties:
* [alert](https://github.com/idega/camunda/wiki/Property-(alert));
* [comment](https://github.com/idega/camunda/wiki/Property-(comment));
* [default](https://github.com/idega/camunda/wiki/Property-(default));
* [hidden](https://github.com/idega/camunda/wiki/Property-(hidden));
* [inner](https://github.com/idega/camunda/wiki/Property-(inner));
* [readonly](https://github.com/idega/camunda/wiki/Property-(readonly));
* [required](https://github.com/idega/camunda/wiki/Property-(required));
* [styleClass](https://github.com/idega/camunda/wiki/Property-(styleClass));
* [trailing](https://github.com/idega/camunda/wiki/Property-(trailing));
* [type](https://github.com/idega/camunda/wiki/Property-(type));
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/output-list-ui-example.png)
### Code example
```
    id="string_optional_attachments" 
    label="Other relevant attachments" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="list" />
        <camunda:property 
            id="option" 
            value="construction_drawing" 
            name="Longitudinal and cross-sectional drawing drawing for infiltration bed or ground bed"/>
        <camunda:property 
            id="option" 
            value="ocular_analysis" 
            name="Result from screen analysis or perculation test if application refers to an infiltration bed"/>
        <camunda:property 
            id="option" 
            value="summary" 
            name="A summary of which properties will use a common sewage system, the property owners' name and a statement of how the properties are intended to be used"/>
    </camunda:properties>
</camunda:formField>
```