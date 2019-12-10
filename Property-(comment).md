### Definition
* Property defines message which will be displayed as text explaining input;
* This property can be used in all custom fields;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-info-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-info-editor-example.png)
### Code example
```
<camunda:formField 
    id="string_recipient_type" 
    label="After the purification, water is led to" 
    type="string">
    <camunda:properties>
        **<camunda:property **
            **id="comment" **
            **value="Does not apply infiltrates that have groundwater as recipient" />**
    </camunda:properties>
</camunda:formField>
```