### Definition
* Task is designed to grant access to third party. Each time new user is invited, invitation letter is sent and invited user is added to subscribers of process instance.
* Task type appends form with additional fields:
    * Invitation message
    * Selection of people to invite
    * Selection of people who are inviting
### UI example
![example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-invitation-ui-example.png)
### UI editor example
![Example](https://github.com/idega/camunda/blob/master/docs/images/task-property-type-invitation-editor-example.png)
### Code example
```
<camunda:property id="type" value="invite" />
```