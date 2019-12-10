### Definition
* Property defines way the field will be displayed. Possible options are:
    * text;
    * textarea;
    * tel;
    * email;
    * date;
    * time;
    * radio;
    * checkbox;
    * select;
    * group;
    * group-select;
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-type-editor-example.png)
### Code example
```
<camunda:property id="type" value="..." />
```