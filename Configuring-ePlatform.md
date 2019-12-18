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
* LDAP server connection properties:
    * Property "ldap.auto_sync_enabled" defines if users and groups should be synchronized with LDAP server. Value "false" is loaded by default.
    * Property "ldap.dn.admin" defines administrator user for accessing LDAP server. Value "cn=ldapadm,dc=domain,dc=ldap,dc=idega,dc=is " is loaded by default.	
    * Property "ldap.dn.admin.pass" defines password of administrator user. No default value.
    * Property "ldap.dn.base" defines main directory on LDAP server. Value "ou=domain,dc=ldap,dc=idega,dc=is" is loaded by default.
     * Property "ldap.dn.domain" defines directory for domain on LDAP server. Value "ou=domain,dc=ldap,dc=idega,dc=is" is loaded by default.
     * Property "ldap.dn.groups 	Value "ou=Groups,ou=domain,dc=ldap,dc=idega,dc=is 	
     * Property "ldap.dn.users 	Value "ou=Users,ou=domain,dc=ldap,dc=idega,dc=is 	
     * Property "ldap.domain 	Value "localhost" is loaded by default
     * Property "ldap.ou.domain 	Value "ou=domain" is loaded by default
     * Property "ldap.ou.domain.initialized 	Value "true" is loaded by default
     * Property "ldap.ou.groups 	Value "ou=Groups" is loaded by default
     * Property "ldap.ou.groups.initialized 	Value "false" is loaded by default
     * Property "ldap.ou.users 	Value "ou=Users" is loaded by default
     * Property "ldap.ou.users.initialized 	Value "true" is loaded by default
     * Property "ldap.port 	Value "389" is loaded by default
     * Property "ldap.response.size 	Value "0" is loaded by default
     * Property "ldap.response.timeout Value "0" is loaded by default
     * Property "ldap.timeout 	Value "0" is loaded by default
