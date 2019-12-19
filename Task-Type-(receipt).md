### Definition
* Task type appends form with additional fields:
    * WYSIWYG editor
    * Template ![template-ui](https://github.com/idega/camunda/blob/master/docs/images/template-ui-example.png) which can be edited at http://yourdomain/#/eservices/service/{your_service}/settings ![template-editor](https://github.com/idega/camunda/blob/master/docs/images/template-editor-example.png)
    * Signature chooser which can be edited at http://yourdomain/#/eservices/service/{your_service}/settings ![signature-editor](https://github.com/idega/camunda/blob/master/docs/images/signature-editor-example.png)

### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-receipt-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-receipt-editor-example.png)
### Code example
```
<camunda:property id="type" value="receipt" />
```