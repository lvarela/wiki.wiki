
**SELinux: alternate ssh port**
```
/usr/sbin/semanage port -a -t ssh_port_t -p tcp 2121
```
**SELinux: let haproxy run on any port**
```
setsebool -P haproxy_connect_any 1
```

**NGinx reverse proxy**
```
setsebool -P httpd_can_network_connect 1
```