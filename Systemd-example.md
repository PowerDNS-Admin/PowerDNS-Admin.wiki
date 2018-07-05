Following is an example showing how to run PowerDNS-Admin with systemd

Create new user for powerdnsadmin:

`$ groupadd powerdnsadmin`

Create group for powerdnsadmin:

`$ useradd --system --user-group powerdnsadmin`

Create new systemd service file:

`$ sudo vim /etc/systemd/system/powerdns-admin.service`

```
[Unit]
Description=PowerDNS-Admin
After=network.target

[Service]
Type=simple
User=powerdnsadmin
Group=powerdnsadmin
ExecStart=/opt/web/powerdns-admin/flask/bin/python ./run.py
WorkingDirectory=/opt/web/powerdns-admin
Restart=always

[Install]
WantedBy=multi-user.target

```
Then `sudo systemctl daemon-reload; sudo systemctl start powerdns-admin; sudo systemctl enable powerdns-admin` to start the Powerdns-Admin service and make it run on boot.

Note: Make sure user `powerdnsadmin` has write permission on the `/opt/web/powerdns-admin` web directory. 
