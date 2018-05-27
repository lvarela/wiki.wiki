**Manually renew**
```
[Ubuntu 16.04]
letsencrypt renew
DOMAIN='domainname.com' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
```

**.htaccess**
```
RewriteEngine On
RewriteRule ^.well-known - [L]
```

**Force HTTPS**
```
RewriteEngine On 
RewriteCond %{SERVER_PORT} 80 
RewriteRule ^(.*)$ https://www.example.com/$1 [R=301,L]
```


**Windows**

```
cd \letsencrypt
letsencrypt --renew --forcerenewal
After, select cert in IIS
```


web.config for C:\inetpub\wwwroot\.well-known\acme-challenge
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <staticContent>
            <mimeMap fileExtension="." mimeType="text/plain" />
        </staticContent>
    </system.webServer>
</configuration>
```