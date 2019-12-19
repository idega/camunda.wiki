### Definition
* Task type appends form with additional fields:
    * WYSIWYG editor 
    * Template ![template-ui](https://github.com/idega/camunda/blob/master/docs/images/template-ui-example.png) which can be edited at http://yourdomain/#/eservices/service/{your_service}/settings ![template-editor](https://github.com/idega/camunda/blob/master/docs/images/template-editor-example.png)
    * Signature chooser which can be edited at http://yourdomain/#/eservices/service/{your_service}/settings ![signature-editor](https://github.com/idega/camunda/blob/master/docs/images/signature-editor-example.png)
* PDF file is generated from filled template when task is submitted

### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-decision-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-decision-editor-example.png)
### Code example
```
<camunda:property id="type" value="decision" />
```