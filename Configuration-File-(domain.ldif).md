### domain.ldif
* Configuration allows to set domain name
```
dn: cn=config
changetype: modify
replace: olcReferral
olcReferral: ldap://ldap.domain.idega.is
```