### Code example
```
<camunda:formField 
    id="string_emailAddress" 
    label="Email" 
    type="string">
    <camunda:properties>
        <camunda:property id="type" value="email" />
        <camunda:property id="default" value="#{user.email}" />
        <camunda:property id="alert" value="Please provide data" />
        <camunda:property id="required" value="true" />
    </camunda:properties>
</camunda:formField>
```