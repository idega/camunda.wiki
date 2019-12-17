### Required properties 
[ePlatform](http://idega.is/pages/vorur/eplatform/) requires specific properties set at www.yourhostname.is/workspace/developer/applicationproperties/
* Camunda BPM Platform connection properties:
    * Property "camunda.case_viewer_path" defines where form viewer component is located. Value "/#/cases/caseview/" is loaded by default.
    * Property "camunda.connector_host" defines host of current server which should be passed in Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/). Value "http://www.yourhostname.is" is used by default.
    * Property "camunda.connector_only_http" defines if Camunda HTTP [connector](https://docs.camunda.org/manual/7.7/reference/connect/http-connector/) can access HTTPS protocol or not. Value "false" is loaded by default.
    * Property "camunda.domain" defines domain name and port where Camunda BPM Platform is deployed. Example: http://localhost:8090
    * Property "camunda.engine_path" defines URI to default engine of Camunda BPM Platform. Value "/camunda/engine/default" is loaded by default.
    * Property "camunda.security.enable" allows to secure [Camunda REST services](https://docs.camunda.org/manual/7.7/reference/rest/) when needed. Value 'false' is loaded by default.
    * Property "camunda.security.initialized" defines if user initialized for secure [Camunda REST services](https://docs.camunda.org/manual/7.7/reference/rest/) access at LDAP server. Value 'false' is loaded by default.
    * Property "camunda.security.password" defines password for accessing [Camunda REST services](https://docs.camunda.org/manual/7.7/reference/rest/). Default value if random sequence of symbols.
    * Property "camunda.security.username" defines username for accessing [Camunda REST services](https://docs.camunda.org/manual/7.7/reference/rest/). Value "Administrator" is loaded by default.
