### Definition
* Property defines way the field will be displayed. Possible options are:
    * [text](https://www.w3schools.com/tags/att_input_type_text.asp);
    * textarea;
    * [tel](https://www.w3schools.com/tags/att_input_type_tel.asp);
    * [email](https://www.w3schools.com/tags/att_input_type_email.asp);
    * [date](https://www.w3schools.com/tags/att_input_type_date.asp);
    * [time](https://www.w3schools.com/tags/att_input_type_time.asp);
    * [radio](https://www.w3schools.com/tags/att_input_type_radio.asp);
    * [checkbox](https://www.w3schools.com/tags/att_input_type_checkbox.asp);
    * select;
    * [file](https://www.w3schools.com/tags/att_input_type_file.asp);
    * group;
    * group-select;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-type-editor-example.png)
### Code example
```
<camunda:property id="type" value="..." />
```