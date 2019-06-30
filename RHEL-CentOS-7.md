

### Check for sec updates
`yum --security check-update`

#### Fix (Booting from Hard Disk...) Error
#### or KVM Guest cannot boot
```
1. Boot from centos cd (iso)
2. Select Troubleshooting
3. chroot /mnt/sysimage
4. /sbin/grub2-install /dev/vda
5. exit
6. init 6
7. The boot process can take a while
8. After booting run grub2-mkconfig -o /boot/grub2/grub.cfg
```



**Tomcat install**
```
install tomcat on /opt/tomcat
groupadd tomcat
useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
chown -hR tomcat:tomcat /opt/tomcat
usermod -a -G tomcat myuser


vim /etc/systemd/system/tomcat85.service
```

```
[Unit]
Description=Tomcat
After=network.target

[Service]
User=tomcat
WorkingDirectory=/opt/tomcat
Environment=JRE_HOME=/usr/lib/jvm/jre
Environment=JAVA_HOME=/usr/lib/jvm/jre
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINE_BASE=/opt/tomcat
Environment='CATALINA_OPTS=-Dfile.encoding=ISO-8859-1'
Environment='JAVA_OPTS=-server -Xms512M -Xmx1G -Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom  -XX:+UseConcMarkSweepGC -Djava.net.preferIPv4Stack=true -Dsun.net.inetaddr.ttl=0'
ExecStart=/opt/tomcat/bin/catalina.sh run
ExecStop=/opt/tomcat/bin/shutdown.sh
SyslogIdentifier=tomcat-%i

[Install]
WantedBy=multi-user.target
```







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