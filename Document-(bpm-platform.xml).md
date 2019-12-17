### Tips
[bpm-platform.xml](https://docs.camunda.org/manual/7.7/installation/full/tomcat/manual/#add-bpm-platform-xml) file is main configuration file of [Camunda process engine](https://docs.camunda.org/manual/7.7/user-guide/process-engine/process-engine-concepts/). There are few important settings specific to ePlatform:
* In [properties](https://docs.camunda.org/manual/7.11/user-guide/spring-boot-integration/configuration/#camunda-engine-properties) section use [history](https://docs.camunda.org/manual/7.7/reference/deployment-descriptors/tags/process-engine/#configuration-properties) property: `<property name="history">full</property>`
* [LdapIdentityProviderPlugin](https://docs.camunda.org/manual/7.7/user-guide/process-engine/identity-service/#configuration-properties-of-the-ldap-plugin) must have these properties:
    * `<property name="userSearchFilter">(objectClass=inetOrgPerson)</property>`
    * `<property name="userIdAttribute">cn</property>`
    * `<property name="userFirstnameAttribute">givenName</property>`
    * `<property name="userLastnameAttribute">sn</property>`
    * `<property name="userEmailAttribute">mail</property>`
    * `<property name="userPasswordAttribute">userPassword</property>`
    * `<property name="groupSearchFilter">(objectClass=groupOfUniqueNames)</property>`
    * `<property name="groupIdAttribute">ou</property>`
    * `<property name="groupNameAttribute">cn</property>`
    * `<property name="groupTypeAttribute">businessCategory</property>`
    * `<property name="groupMemberAttribute">uniqueMember</property>`
### Example
```
<?xml version="1.0" encoding="UTF-8"?>
<bpm-platform
	xmlns="http://www.camunda.org/schema/1.0/BpmPlatform"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.camunda.org/schema/1.0/BpmPlatform http://www.camunda.org/schema/1.0/BpmPlatform ">

	<job-executor>
		<job-acquisition name="default" />
	</job-executor>

	<process-engine name="default">
		<job-acquisition>default</job-acquisition>
		<configuration>org.camunda.bpm.engine.impl.cfg.StandaloneProcessEngineConfiguration</configuration>
		<datasource>java:jdbc/ProcessEngine</datasource>
		<properties>
			<property name="history">full</property>
			<property name="databaseSchemaUpdate">false</property>
			<property name="authorizationEnabled">true</property>
			<property name="jobExecutorDeploymentAware">true</property>
			<!-- <property name="transactionManagerJndiName">java:comp/UserTransaction</property> -->
		</properties>

		<plugins>
			<!-- plugin enabling Process Application event listener support -->
			<plugin>
				<class>org.camunda.bpm.application.impl.event.ProcessApplicationEventListenerPlugin</class>
			</plugin>

			<!-- plugin enabling integration of camunda Spin -->
			<plugin>
				<class>org.camunda.spin.plugin.impl.SpinProcessEnginePlugin</class>
			</plugin>

			<!-- plugin enabling connect support -->
			<plugin>
				<class>org.camunda.connect.plugin.impl.ConnectProcessEnginePlugin</class>
			</plugin>

			<!-- LDAP CONFIGURATION -->
			<!-- Uncomment this section in order to enable LDAP support for this process 
				engine -->
			<!-- Adjust configuration, see ( http://docs.camunda.org/latest/guides/user-guide/#process-engine-identity-service-the-ldap-identity-service 
				) -->

			<!-- LDAP CONFIGURATION -->
			<!-- Uncomment this section in order to enable LDAP support for this process 
				engine -->
			<!-- Adjust configuration, see ( http://docs.camunda.org/latest/guides/user-guide/#process-engine-identity-service-the-ldap-identity-service 
				) -->

			<plugin>
				<class>org.camunda.bpm.identity.impl.ldap.plugin.LdapIdentityProviderPlugin</class>
				<properties>

					<property name="serverUrl">ldap://127.0.0.1:389/</property>
					<property name="acceptUntrustedCertificates">true</property>
					<property name="managerDn">cn=ldapadm,dc=ldap,dc=idega,dc=is</property>
					<property name="managerPassword"></property>

					<property name="baseDn">dc=ldap,dc=idega,dc=is</property>

					<property name="userSearchBase"></property>
					<property name="userSearchFilter">(objectClass=inetOrgPerson)</property>

					<property name="userIdAttribute">cn</property>
					<property name="userFirstnameAttribute">givenName</property>
					<property name="userLastnameAttribute">sn</property>
					<property name="userEmailAttribute">mail</property>
					<property name="userPasswordAttribute">userPassword</property>

					<property name="groupSearchBase"></property>
					<property name="groupSearchFilter">(objectClass=groupOfUniqueNames)</property>

					<property name="groupIdAttribute">ou</property>
					<property name="groupNameAttribute">cn</property>
					<property name="groupTypeAttribute">businessCategory</property>
					<property name="groupMemberAttribute">uniqueMember</property>
				</properties>
			</plugin>

			<!-- LDAP CONFIGURATION -->
			<!-- The following plugin allows you to grant administrator authorizations 
				to an existing LDAP user -->

			<plugin>
				<class>org.camunda.bpm.engine.impl.plugin.AdministratorAuthorizationPlugin</class>
				<properties>
					<property name="administratorUserName">ldapadm</property>
				</properties>
			</plugin>
	</process-engine>
</bpm-platform>
```