**Manually renew**
```
[Ubuntu 16.04]
letsencrypt renew
DOMAIN='domainname.com' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
```