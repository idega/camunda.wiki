### Code example
```
<camunda:formField 
    id="string_ownerPhoneNumber" 
    label="Phone" 
    type="string">
    <camunda:properties>
        <camunda:property 
            id="type" 
            value="tel" />
        <camunda:property 
            id="default" 
            value="#{user.phone.number}" />
        <camunda:property 
            id="required" 
            value="true" />
        <camunda:property 
            id="alert" 
            value="Please provide data" />
    </camunda:properties>
</camunda:formField>
```