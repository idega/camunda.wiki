### Definition
* Property defines who can view or edit current task
* This property can be used in all user tasks
* The value consist of role name and comma separated privileges:
    * The role name can be any sequence of symbols and should be assigned to group:
        1. Go to `http://domain.com/workspace/content/users/?iw_language=en` 
        2. Choose group to assign role: ![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-role-group-editor-example.png)
        3. Enter value of new role: ![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-role-creation-editor-example.png)
        4. Select checkbox near new role: ![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-role-assingment-editor-example.png)
        * Conventional roles used are:
            * Owner: bpm_**process_name**_owner
            * Handler: bpm_**process_name**_handler
            * Invited: bpm_**process_name**_invited
    * The comma separated privileges can have these values only:
        * read
        * write
        * read,write
### [BPMN editor](https://bpmn.idega.is) example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-role-editor-example.png)
### Code example
```
<bpmn2:userTask 
    id="random_task" 
    name="Random Task" 
    camunda:formKey="random_form">
    <bpmn2:extensionElements>
        ...
        <camunda:properties>
            <camunda:property name="role" value="bpm_random_task_owner:read,write" />
        </camunda:properties>
        ...
    </bpmn2:extensionElements>
</bpmn2:userTask>
```