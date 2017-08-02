
WP post install directory security
```
chown myuser:apache -R /var/www/html 
find . -type d -exec chmod 755 {} \; 
find . -type f -exec chmod 644 {} \; 
```