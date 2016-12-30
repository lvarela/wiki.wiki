```
yum install perl-libwww-perl unzip bind-utils perl-Net-SSLeay
cd /tmp
wget  https://download.configserver.com/csf.tgz
tar zxvf csf.tgz
cd  csf
./install.sh
rm -rf /tmp/csf
rm /tmp/csf.tgz
sudo /etc/csf/csftest.pl
```
[CentOS 7 install](https://www.vultr.com/docs/setup-csf-on-centos-7)