### Tips
* Handler class must implement interface com.idega.camunda.connector.handler.CamundaServiceTaskExecutable
```
package com.idega.camunda.connector.handler;

import com.idega.camunda.connector.model.ConnectorData;

public interface CamundaServiceTaskExecutable {

	public void execute(ConnectorData data) throws Exception;

}
```
* Handler class must implement interface com.idega.camunda.service.MessagingBean
```
package com.idega.camunda.service;

import java.util.List;

import com.idega.camunda.connector.model.message.Message;

public interface MessagingBean {
	
	public List<Message> getMessages() throws Exception;

}
```