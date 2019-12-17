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