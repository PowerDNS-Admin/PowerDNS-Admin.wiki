Host1: PowerDNS Authoritative Server + PowerDNS Recursor
Host2: PowerDNS Authoritative Server + PowerDNS Recursor
Host3: PowerDNS-Admin Web interface

Host1 & Host2: 
```
yum clean all &&
yum -y install deltarpm && yum -y erase WALinuxAgent microcode_ctl && yum -y update 
# PowerDNS Authoritative Server - version 4.0.X https://repo.powerdns.com/#centos
yum install epel-release yum-plugin-priorities &&
curl -o /etc/yum.repos.d/powerdns-auth-40.repo https://repo.powerdns.com/repo-files/centos-auth-40.repo &&
yum install pdns || yum update pdns 
# PowerDNS Recursor - version 4.0.X
yum install epel-release yum-plugin-priorities &&
curl -o /etc/yum.repos.d/powerdns-rec-40.repo https://repo.powerdns.com/repo-files/centos-rec-40.repo &&
yum install pdns-recursor || yum update pdns-recursor
```
Edit config pdns and pdns-recursor, my config worked with galera mariadb cluster

Install and configure PowerDNS-admin

Create service
```
# cat /etc/systemd/system/powerdns-admin.service 
[Unit]
Description=PowerDNS-Admin
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/etc/python/flask
Environment="PATH=/etc/python/flask/bin"
ExecStart=/usr/bin/bash -c 'cd /etc/python; /usr/bin/virtualenv flask; source ./flask/bin/activate; /etc/python/flask/bin/python2 /etc/python/PowerDNS-Admin/run.py'
WorkingDirectory=/etc/python/PowerDNS-Admin
Environment="PATH=/etc/python/PowerDNS-Admin"
Restart=always

[Install]
WantedBy=multi-user.target
```
