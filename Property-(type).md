### Definition
* Property defines way the field will be displayed. Possible options are:
    * [Checkbox](https://github.com/idega/camunda/wiki/Input-(checkbox))
    * [Color](https://github.com/idega/camunda/wiki/Input-(color))
    * [Date](https://github.com/idega/camunda/wiki/Input-(date))
    * [E-Mail](https://github.com/idega/camunda/wiki/Input-(eMail))
    * [File](https://github.com/idega/camunda/wiki/Input-(file))
    * [Google Map](https://github.com/idega/camunda/wiki/Input-(google-map))
    * [Groups of Elements](https://github.com/idega/camunda/wiki/Input-(group))
    * [List](https://github.com/idega/camunda/wiki/Output-(list))
    * [Map](https://github.com/idega/camunda/wiki/Input-(map))
    * [Name](https://github.com/idega/camunda/wiki/Input-(name))
    * [Number](https://github.com/idega/camunda/wiki/Input-(number))
    * [Paragraph](https://github.com/idega/camunda/wiki/Output-(paragraph))
    * [Password](https://github.com/idega/camunda/wiki/Input-(password))
    * [Social Security Number](https://github.com/idega/camunda/wiki/Input-(personal-id))
    * [Subtitle](https://github.com/idega/camunda/wiki/Output-(subtitle))
    * [Phone Number](https://github.com/idega/camunda/wiki/Input-(phone))
    * [Postal Code](https://github.com/idega/camunda/wiki/Input-(postal-code))
    * [Radio Box](https://github.com/idega/camunda/wiki/Input-(radio))
    * [Simple Text](https://github.com/idega/camunda/wiki/Input-(text))
    * [Table](https://github.com/idega/camunda/wiki/Input-(table))
    * [Textarea](https://github.com/idega/camunda/wiki/Input-(textarea))
    * [Time](https://github.com/idega/camunda/wiki/Input-(time))
    * [URL](https://github.com/idega/camunda/wiki/Input-(url))
* The value can be simple text or [expression](https://docs.oracle.com/javaee/6/tutorial/doc/gjddd.html)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/property-type-editor-example.png)
### Code example
```
<camunda:property id="type" value="..." />
```