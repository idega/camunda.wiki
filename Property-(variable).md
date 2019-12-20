### Definition
* Property defines included visual component
* This property can be used in custom fields of "group" type
* The value can be variable name like "string_owner_name" or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-variable-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/input-group-editor-example.png)
![Example](https://github.com/idega/camunda/blob/master/docs/images/input-group-properties-editor-example.png)
### Code example
```
```
<!-- 
    Defining first inner field 
-->
<camunda:formField 
    id="string_first_description" 
    label="First description" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="inner" 
            value="true" />
    </camunda:properties>
</camunda:formField>

<!-- 
    Defining second inner field 
-->
<camunda:formField 
    id="string_second_description" 
    label="Second description" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="inner" 
            value="true" />
    </camunda:properties>
</camunda:formField>

<!-- 
    Defining third inner field 
-->
<camunda:formField 
    id="string_third_description" 
    label="Third description" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="inner" 
            value="true" />
    </camunda:properties>
</camunda:formField>

<!-- 
    Defining fourth inner field 
-->
<camunda:formField 
    id="string_other_description" 
    label="Other description" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="inner" 
            value="true" />
    </camunda:properties>
</camunda:formField>

<!-- 
    Defining group of inner fields
-->
<camunda:formField 
    id="string_group" 
    type="string"
    label="2. Manager">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="group" />
        <camunda:property 
            id="default" 
            value="1" />
        <camunda:property 
            id="variable" 
            value="string_first_description" />
        <camunda:property 
            id="variable" 
            value="string_second_description" />
        <camunda:property 
            id="variable" 
            value="string_third_description" />
        <camunda:property 
            id="variable" 
            value="string_other_description" />
    </camunda:properties>
</camunda:formField>
```
```