### Definition
* Property defines [select](https://www.w3schools.com/tags/tag_select.asp) item, [checkbox](https://www.w3schools.com/tags/att_input_type_checkbox.asp) or [radio](https://www.w3schools.com/tags/att_input_type_radio.asp) box;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-option-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-option-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_water_protection_area" 
    label="Cistern is located within a water protection area" 
    type="string">
    <camunda:properties>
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