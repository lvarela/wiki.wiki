### Configure email 

1. Edit ~/etc/mail.rc (su into the OMDs instance user)

```
set smtp=smtp.myserver.net:587
set smtp-auth-user=myuser
set smtp-auth-password=mypass
set smtp-auth=login
set ssl-verify=ignore

```