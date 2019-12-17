### Tips
* Handler class must implement interface
```
package com.idega.camunda.connector.handler;

import com.idega.camunda.connector.model.ConnectorData;

public interface CamundaServiceTaskExecutable {

	public void execute(ConnectorData data) throws Exception;

}
```