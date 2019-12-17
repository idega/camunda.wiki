### Tips
* Handler class must implement interface com.idega.camunda.connector.handler.CamundaServiceTaskExecutable
```
package com.idega.camunda.connector.handler;

import com.idega.camunda.connector.model.ConnectorData;

public interface CamundaServiceTaskExecutable {

	public void execute(ConnectorData data) throws Exception;

}
```