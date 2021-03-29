### Definition
* Property defines, that this field contains the sum of the group inner fields values
* This property can be used in the field with type "number"
* The value can be one variable name like "string_expensesAmountYear" or several variable names separated by "|" like "string_expensesAmountYear|string_estimatedExpenses"
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/sumFields_fields.png)
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/sumFields_BPMN_diagram.png)
### Code example
```
<!-- 
    Defining inner field, which can be repetitive and which sum will be calculated and shown in the field with sumFields property
-->
<camunda:formField id="string_expensesAmountYear" label="Expenses amount year" type="string">
	<camunda:properties>
		  <camunda:property id="type" value="number" />
		  <camunda:property id="inner" value="true" />
		  <camunda:property id="readonly" value="true" />
	</camunda:properties>
</camunda:formField>

<!-- 
    Group field 
-->
<camunda:formField id="string_ownerFinanceOfTasks" label="Owner finance of tasks" type="string">
	<camunda:properties>
		  <camunda:property id="type" value="group" />
		  <camunda:property id="default" value="3" />
		  <camunda:property id="variable" value="string_estimatedExpenses" />
		  <camunda:property id="variable" value="string_expensesAmountYear" />
		  <camunda:property id="styleClass" value="group-element-without-headers group-element-2-elements-one-line" />
		  <camunda:property id="readonly" value="true" />
	</camunda:properties>
</camunda:formField>

<!-- 
    Field which will show the sum
-->
<camunda:formField id="string_ownerTotalCost" label="Owner total cost" type="string">
	<camunda:properties>
		  <camunda:property id="type" value="number" />
		  <camunda:property id="readonly" value="true" />
		  <camunda:property id="sumFields" value="string_expensesAmountYear" />
	</camunda:properties>
</camunda:formField>
```