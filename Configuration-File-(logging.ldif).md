### logging.ldif
The following configuration allow to set log level
```
dn: cn=config
changetype: modify
replace: olcLogLevel
olcLogLevel: stats
```