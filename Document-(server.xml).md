## Resources
### Database connection
```
<Resource 
    name="jdbc/ProcessEngine"
    auth="Container"
    type="javax.sql.DataSource" 
    factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
    uniqueResourceName="process-engine"
    driverClassName="com.mysql.jdbc.Driver" 
    url="jdbc:mysql://127.0.0.1:3306/camunda"
    defaultTransactionIsolation="READ_COMMITTED"
    username="camunda"  
    password="password"
    maxActive="20"
    minIdle="5" />
```

### Process Engine Service
```
<Resource 
    name="global/camunda-bpm-platform/process-engine/ProcessEngineService!org.camunda.bpm.ProcessEngineService"
    auth="Container"
    type="org.camunda.bpm.ProcessEngineService"
    description="camunda BPM platform Process Engine Service"
    factory="org.camunda.bpm.container.impl.jndi.ProcessEngineServiceObjectFactory" />
```

### Process Application Service
```
<Resource 
    name="global/camunda-bpm-platform/process-engine/ProcessApplicationService!org.camunda.bpm.ProcessApplicationService" 
    auth="Container"
    type="org.camunda.bpm.ProcessApplicationService"
    description="camunda BPM platform Process Application Service"
    factory="org.camunda.bpm.container.impl.jndi.ProcessApplicationServiceObjectFactory" />
```

## HTTP Connector Configuration
```
<Connector
    acceptorThreadCount="2"
    connectionTimeout="60000"
    keepAliveTimeout="60000"
    maxConnections="-1"
    maxCookieCount="-1"
    maxThreads="800"
    minSpareThreads="100"
    processorCache="800"
    port="8080"
    protocol="org.apache.coyote.http11.Http11NioProtocol"
    redirectPort="8443" />
```

## Listener
```
<Listener className="org.camunda.bpm.container.impl.tomcat.TomcatBpmPlatformBootstrap" />
```