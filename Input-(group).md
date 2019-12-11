### Definition
* A [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) which allows to group other [form fields](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) by defining:
    * Property [variable](https://github.com/idega/camunda/wiki/Property-(variable)) defines which [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) should be included to group. It is important that:
        * Included [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) must be created first;
        * Included [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield) must have property [variable](https://github.com/idega/camunda/wiki/Property-(variable)) set to "true";
    * Property [default](https://github.com/idega/camunda/wiki/Property-(default)) defines amount of times this group should be repeated by default in this [form field](https://docs.camunda.org/manual/7.7/reference/bpmn20/custom-extensions/extension-elements/#formfield): 
        * Rendered groups amount can be increased by using "+" button: ![example](https://github.com/idega/camunda/blob/master/docs/images/input-group-plus-ui-example.png)
        * Rendered groups amount can be decreased by using "x" button: ![example](https://github.com/idega/camunda/blob/master/docs/images/input-group-minus-ui-example.png)
        * If no [default](https://github.com/idega/camunda/wiki/Property-(default)) property is defined, it is assumed that group should not be repeated;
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
* [variable](https://github.com/idega/camunda/wiki/Property-(variable));
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-group-plus-ui-example.png)
![example](https://github.com/idega/camunda/blob/master/docs/images/property-variable-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/input-group-editor-example.png)
![Example](https://github.com/idega/camunda/blob/master/docs/images/input-group-properties-editor-example.png)
### Code example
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