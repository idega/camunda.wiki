### Tips
* Handler class must be placed on one of [ePlatform](http://idega.is/pages/vorur/eplatform/) modules
* Handler class must implement interface com.idega.camunda.connector.handler.CamundaServiceTaskExecutable to support Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/) 
```
package com.idega.camunda.connector.handler;

import com.idega.camunda.connector.model.ConnectorData;

public interface CamundaServiceTaskExecutable {

	public void execute(ConnectorData data) throws Exception;

}
```
* Handler class must implement interface com.idega.camunda.service.MessagingBean to support localization 
```
package com.idega.camunda.service;

import java.util.List;

import com.idega.camunda.connector.model.message.Message;

public interface MessagingBean {
	
	public List<Message> getMessages() throws Exception;

}
```
* Implementation can do whatever that it requires on [ePlatform](http://idega.is/pages/vorur/eplatform/)
```
/*
 * (non-Javadoc)
 * @see com.idega.camunda.connector.handler.CamundaServiceTaskExecutable#execute(com.idega.camunda.connector.model.ConnectorData)
 */
@Override
public void execute(ConnectorData data) throws Exception {
    // Whatever I need...
}
```
* [ePlatform](http://idega.is/pages/vorur/eplatform/) provides class that allows to get important information about process

```
package com.idega.camunda.connector.model;

import java.io.Serializable;
import java.util.Collection;
import java.util.List;

import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlRootElement;
import javax.xml.bind.annotation.XmlTransient;

import org.codehaus.jackson.annotate.JsonIgnoreProperties;

import com.idega.block.process.data.Case;
import com.idega.user.data.User;

@XmlRootElement
@JsonIgnoreProperties(ignoreUnknown = true)
@XmlAccessorType(XmlAccessType.FIELD)
public class ConnectorData implements Serializable {

	private static final long serialVersionUID = -217214862108137128L;

	private String procDefId;

	private String procInstId;

	private String taskId;

	private String executorUniqueId;

	private String handlerBean;

	private List<Variable> variables;

	/* This property is not required by Camunda connector */
	@XmlTransient
	private com.idega.user.data.bean.User sender;

	/* This property is not required by Camunda connector */
	@XmlTransient
	private Collection<User> receivers;

	/* This property is not required by Camunda connector */
	@XmlTransient
	private Case theCase;

	/* This property is not required by Camunda connector */
	private String message;

	/* This property is not required by Camunda connector */
	private String subject;

	private Boolean statusChanged = Boolean.FALSE;
	private String changedStatusTo = null;

	@XmlTransient
	private List<Attachment> attachments;

	public String getProcDefId() {
		return procDefId;
	}

	public void setProcDefId(String procDefId) {
		this.procDefId = procDefId;
	}

	public String getProcInstId() {
		return procInstId;
	}

	public void setProcInstId(String procInstId) {
		this.procInstId = procInstId;
	}

	public String getTaskId() {
		return taskId;
	}

	public void setTaskId(String taskId) {
		this.taskId = taskId;
	}

	public String getExecutorUniqueId() {
		return executorUniqueId;
	}

	public void setExecutorUniqueId(String executorUniqueId) {
		this.executorUniqueId = executorUniqueId;
	}

	public List<Variable> getVariables() {
		return variables;
	}

	public void setVariables(List<Variable> variables) {
		this.variables = variables;
	}

	public String getHandlerBean() {
		return handlerBean;
	}

	public void setHandlerBean(String handlerBean) {
		this.handlerBean = handlerBean;
	}

	public String getMessage() {
		return message;
	}

	public void setMessage(String message) {
		this.message = message;
	}

	public String getSubject() {
		return subject;
	}

	public void setSubject(String subject) {
		this.subject = subject;
	}

	public com.idega.user.data.bean.User getSender() {
		return sender;
	}

	public void setSender(com.idega.user.data.bean.User sender) {
		this.sender = sender;
	}

	public Collection<User> getReceivers() {
		return receivers;
	}

	public void setReceivers(Collection<User> receivers) {
		this.receivers = receivers;
	}

	public Case getTheCase() {
		return theCase;
	}

	public void setTheCase(Case theCase) {
		this.theCase = theCase;
	}

	public List<Attachment> getAttachments() {
		return attachments;
	}

	public void setAttachments(List<Attachment> attachments) {
		this.attachments = attachments;
	}

	public Boolean getStatusChanged() {
		return statusChanged;
	}

	public void setStatusChanged(Boolean statusChanged) {
		this.statusChanged = statusChanged;
	}

	public String getChangedStatusTo() {
		return changedStatusTo;
	}

	public void setChangedStatusTo(String changedStatusTo) {
		this.changedStatusTo = changedStatusTo;
	}

	@Override
	public String toString() {
		return "Proc. def. ID: " + getProcDefId() + ", proc. inst. ID: " + getProcInstId() + ", task ID: " + getTaskId() +
				", handler bean: " + getHandlerBean() + ", executor unique ID: " + getExecutorUniqueId() + ", variables: " + getVariables();
	}

}
```