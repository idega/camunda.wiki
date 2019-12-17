### Tips
* Configuration allows to set domain name for LDAP server
```
dn: cn=config
changetype: modify
replace: olcReferral
olcReferral: ldap://ldap.domain.idega.is
```