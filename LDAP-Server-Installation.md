### Tips
This is recommended configuration of LDAP server for integration of [ePlatform](http://idega.is/pages/vorur/eplatform/) and Camunda framework 
Please create following configuration files before proceeding with installation:
* [base.ldif](https://github.com/idega/camunda/wiki/Configuration-File-(base.ldif))
* [database.ldif](https://github.com/idega/camunda/wiki/Configuration-File-(database.ldif))
* [domain.ldif](https://github.com/idega/camunda/wiki/Configuration-File-(domain.ldif))
* [logging.ldif](https://github.com/idega/camunda/wiki/Configuration-File-(logging.ldif))
* [monitor.ldif](https://github.com/idega/camunda/wiki/Configuration-File-(monitor.ldif))
### CentOS 7
```
#!/bin/bash
#
# Install required stuff
# It is important to reinstall all these packages when cleaning
#
yum install -y openldap openldap-servers openldap-clients;

#
# initializing files
#
service slapd restart

#
# Creating new database cache
#
cp /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG
chown -R ldap:ldap /var/lib/ldap/*
restorecon -F -R /var/lib/ldap/*

#
# Copy all files from /etc/openldap/slapd
#
chown -R ldap:ldap /etc/openldap/slapd.d/*
restorecon -F -R /etc/openldap/slapd.d/*

#
# making certificates readable
#
chmod o+r /etc/pki/tls/certs/chain.pem
chmod o+r /etc/pki/tls/certs/cert.pem
chmod o+r /etc/pki/tls/private/privkey.pem

#
# Replacing password
#
slappasswd -h {SSHA} -s ldppassword

#
# Paste password hash here
# Modify password on /etc/ldap/slapd.d/database.ldif
#
ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/openldap/slapd.d/database.ldif;

#
# Additional libs
#
ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/cosine.ldif;
ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/inetorgperson.ldif;

#
# Configure domain
#
ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/openldap/slapd.d/domain.ldif;

#
# Configure logging
#
ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/openldap/slapd.d/logging.ldif;

#
# Restarting logging service
#
service rsyslog restart

#
# Setting directory configuration
#
ldapadd -x -D cn=ldapadm,dc=camunda,dc=l4p1n45,dc=lt -W -f /etc/openldap/slapd.d/base.ldif;

#
# Importing certificates
#
ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/openldap/slapd.d/certs.ldif -d -1;
```