### Definition
* Property defines [select](https://www.w3schools.com/tags/tag_select.asp) item, [checkbox](https://www.w3schools.com/tags/att_input_type_checkbox.asp) or [radio](https://www.w3schools.com/tags/att_input_type_radio.asp) box;
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-email-ui-example.png)
### Code example
```
<camunda:formField 
    id="string_emailAddress" 
    label="Email" 
    type="string">
    <camunda:properties>
        <camunda:property id="type" value="email" />
    </camunda:properties>
</camunda:formField>
```