### Definition
* Property defines [select](https://www.w3schools.com/tags/tag_select.asp) item, [checkbox](https://www.w3schools.com/tags/att_input_type_checkbox.asp) or [radio](https://www.w3schools.com/tags/att_input_type_radio.asp) box;
* The value should be [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/property-options-ui-example.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-options-editor-example.png)
### Code example
```
<camunda:property id="options" value="#{cistern.placemantOptions}" />
```