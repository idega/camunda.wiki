### Definition
* A form field representing input of e-mail address;
* Property "[type](https://github.com/idega/camunda/wiki/Property-(type))" should be set to "email";
* Should be used with "[alert](https://github.com/idega/camunda/wiki/Property-(alert))" property to inform about wrong email value;
### Supported properties:
* alert;
* comment;
* default;
* hidden;
* inner;
* readonly;
* required;
* trailing;
* type;
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/input-email-ui-example.png)
### Code example
```
<camunda:formField 
    id="string_emailAddress" 
    label="E-mail" 
    type="string">
    <camunda:properties>
        <camunda:property id="type" value="email" />
        <camunda:property id="alert" value="Wrong input value!" />
    </camunda:properties>
</camunda:formField>
```