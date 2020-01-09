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
* [ePlatform](http://idega.is/pages/vorur/eplatform/) has default variant of service handler. The handler can make decent amount of actions if correct properties are set:
    * [status](https://github.com/idega/camunda/wiki/Task-Property-(status)) to be set after this task will be executed;
    * quotedVariable property defines variable, which can be qouted in message;
    * quotedVariableForMessage property defines variable, which can be qouted in message;
    * overviewAboutVariable - variable's name for {3} in overview - data will be taken from case by provided variable's name. Can be null
    * attachmentVariable attachment which can be used in task;
    * messageForOwner property defines if message should be sent to case's owner. Possible values are "true" or "false".
    * messageForSubscribers property defines if message should be sent to third parties invited to a case. Possible values are "true" or "false".
    * messageForHandler property defines if message should be sent to case's handler(s). Possible values are "true" or "false".
    * needToSendEmail property defines if email should be sent at all. Possible values are "true" or "false".
    * overviewNeeded property defines if overview needs to be included into a message. Possible values are "true" or "false".
    * overview - Enables to add overview about case in a message, i.e. new LocalizedText("message.email.user_message.overview", "ODR: {0}<br />Case number: {1}<br />Consumer: {2}<br/>Seller:{3}")
    * messageSubject - Message's subject, localize, i.e. new LocalizedText("message.email.subject", "This is a subject for email message")
    * messageBody - Message's body, localizable, i.e. new LocalizedText("message.email.body", "This is an actual message")
    * caseLogMessage defines info about case;
```
package com.idega.egov.dashboard.process.handler;

import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Service;

import com.idega.camunda.connector.handler.CamundaServiceTaskExecutable;
import com.idega.camunda.connector.model.ConnectorData;
import com.idega.camunda.connector.model.message.EmailMessage;
import com.idega.camunda.service.MessagingBean;
import com.idega.egov.dashboard.DashboardConstants;
import com.idega.restful.bean.LocalizedText;
import com.idega.util.StringUtil;

@Service("defaultHandlerForServiceTask")
@Scope(BeanDefinition.SCOPE_PROTOTYPE)
public class DefaultHandlerForServiceTask extends DefaultServiceTaskHandler implements CamundaServiceTaskExecutable, MessagingBean {

	private String bundleIdentifier = DashboardConstants.IW_BUNDLE_IDENTIFIER;

	private String status;

	private String quotedVariable;

	private String quotedVariableForMessage;

	private String overviewAboutVariable;

	private String attachmentVariable;

	private Boolean messageForOwner;

	private Boolean messageForSubscribers;

	private Boolean messageForHandler;

	private Boolean needToSendEmail;

	private Boolean overviewNeeded;

	private LocalizedText overview;

	private LocalizedText messageSubject;

	private LocalizedText messageBody;

	private LocalizedText caseLogMessage;

	@Override
	public void execute(ConnectorData data) throws Exception {
		this.bundleIdentifier = StringUtil.isEmpty(data.getBundleIdentifier()) ? DashboardConstants.IW_BUNDLE_IDENTIFIER : data.getBundleIdentifier();
		this.status = data.getStatus();
		this.quotedVariable = data.getQuotedVariable();
		this.quotedVariableForMessage = data.getQuotedVariableForMessage();
		this.overviewAboutVariable = data.getOverviewAboutVariable();
		this.attachmentVariable = data.getAttachmentVariable();
		this.messageForOwner = data.getMessageForOwner();
		this.messageForSubscribers = data.getMessageForSubscribers();
		this.messageForHandler = data.getMessageForHandler();
		this.needToSendEmail = data.getNeedToSendEmail();
		this.overviewNeeded = data.getOverviewNeeded();
		this.overview = data.getOverview();
		this.messageSubject = data.getMessageSubject();
		this.messageBody = data.getMessageBody();
		this.caseLogMessage = data.getCaseLogMessage();

		super.execute(data);
	}

	@Override
	public EmailMessage getOverview() {
		return overview == null ? null : new EmailMessage(overview);
	}

	@Override
	public String getBundleIdentifier() {
		return bundleIdentifier;
	}

	@Override
	public String getStatus() {
		return status;
	}

	@Override
	public String getQuotedVariable() {
		return quotedVariable;
	}

	@Override
	public String getQuotedVariableForMessage() {
		return quotedVariableForMessage;
	}

	@Override
	public String getAttachmentVariable() {
		return attachmentVariable;
	}

	@Override
	public LocalizedText getMessageSubject() {
		return messageSubject;
	}

	@Override
	public LocalizedText getMessageBody() {
		return messageBody;
	}

	@Override
	public LocalizedText getCaseMessage() {
		return caseLogMessage;
	}

	@Override
	public boolean isMessageForOwner() {
		return messageForOwner == null ? false : messageForOwner;
	}

	@Override
	public boolean isMessageForSubscribers() {
		return messageForSubscribers == null ? false : messageForSubscribers;
	}

	@Override
	public boolean isMessageForHandler() {
		return messageForHandler == null ? false : messageForHandler;
	}

	@Override
	public boolean doNeedToSendEmail() {
		return needToSendEmail == null ? false : needToSendEmail;
	}

	@Override
	public String getOverviewAboutVariable() {
		return overviewAboutVariable;
	}

	@Override
	protected boolean isOverviewNeeded() {
		return overviewNeeded == null ? false : overviewNeeded;
	}
}
```