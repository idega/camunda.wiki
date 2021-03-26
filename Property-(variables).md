### Definition
* Property defines included visual component or components
* This property can be used in checkbox or radio fields
* The value can be one variable name like "string_cattle_breed" or several variable names separated by "|" like "string_cattle_breed|string_cattle_number"
* Mapping - this property with id="variables" should have the same attribute "name" as option's attribute "value"
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/options_with_inner_variables.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/option_with_inner_variables_bpmn.png)
### Code example
```
<!-- 
    Defining first inner field 
-->
<camunda:formField id="string_cattle_breed" label="Breed" type="string">
	<camunda:properties>
	  	<camunda:property id="inner" value="true" />
	</camunda:properties>
</camunda:formField>

<!-- 
    Defining second inner field 
-->
<camunda:formField id="string_cattle_number" label="Number" type="string">
	<camunda:properties>
	  <camunda:property id="type" value="number" />
	  <camunda:property id="inner" value="true" />
	</camunda:properties>
</camunda:formField>


<!-- 
    Defining third inner field 
-->
<camunda:formField id="string_horse_breed" label="Breed" type="string">
	<camunda:properties>
	  	<camunda:property id="inner" value="true" />
	</camunda:properties>
</camunda:formField>

<!-- 
    Defining fourth inner field 
-->
<camunda:formField id="string_horse_number" label="Number" type="string">
	<camunda:properties>
		  <camunda:property id="type" value="number" />
		  <camunda:property id="inner" value="true" />
	</camunda:properties>
</camunda:formField>

<!-- 
    Defining group of inner fields
-->
<camunda:formField id="string_planned_animal_stock" label="Planned animal stock" type="string">
	<camunda:properties>
		  <camunda:property id="type" value="checkbox" />
		  <camunda:property id="alert" value="Please provide data" />
		  <camunda:property id="option" value="cattle" name="Cattle" />
		  <camunda:property id="option" value="horse" name="Horse" />
		  <camunda:property id="variables" name="cattle" value="string_cattle_breed|string_cattle_number" />
		  <camunda:property id="variables" name="horse" value="string_horse_breed|string_horse_number" />
		  <camunda:property id="required" value="true" />
	</camunda:properties>
</camunda:formField>
```