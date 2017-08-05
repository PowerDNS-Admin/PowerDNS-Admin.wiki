Following is an example showing how to run PowerDNS-Admin with systemd

Create new systemd service file:

`$ sudo vim /etc/systemd/system/powerdns-admin.service`

```
[Unit]
Description=PowerDNS-Admin
After=network-online.target

[Service]
Type=simple
User=powerdnsadmin
Group=powerdnsadmin
ExecStart=/opt/web/powerdns-admin/run.py
WorkingDirectory=/opt/web/powerdns-admin
#Set any additonal/custom environment variables
#Environment="PATH=/opt/web/powerdns-admin"
Restart=always

[Install]
WantedBy=multi-user.target

```
Then `sudo systemctl daemon-reload; sudo systemctl start powerdns-admin` to start the Powerdns-Admin service.
