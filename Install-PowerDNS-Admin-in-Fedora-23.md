This guide was tested on the server version of Fedora 23. This guide can be followed from a bare bones Fedora server install and should apply to most users.

### Pre-requisites:
- git
- gcc (it is a requirement for some pip installs)
- redhat-rpm-config (it is a requirement for some pip installs)
- python-pip
- python-devel
- python-virtualenv
- community-mysql-libs (or mariadb-libs if you are using MariaDB)
- community-mysql-devel (or mariadb-devel if you are using MariaDB)
- libgsasl-devel 
- openldap-devel
- openssl-devel
- libffi-devel

### Database preparation
Follow the [Prepare MySQL or MariaDB Database for PowerDNS-Admin](Prepare-MySQL-or-MariaDB-Database-for-PowerDNS-Admin) guide to get your database ready.
 
### Step-by-step installation
1. [ivan@fedora23 ~]$ `sudo dnf install git gcc redhat-rpm-config python-pip python-devel python-virtualenv community-mysql-libs community-mysql-devel libgsasl-devel openldap-devel openssl-devel`
2. [ivan@fedora23 ~]$ `git clone https://github.com/ngoduykhanh/PowerDNS-Admin.git`
3. [ivan@fedora23 ~]$ `cd PowerDNS-Admin`
4. [ivan@fedora23 PowerDNS-Admin]$ `virtualenv flask`
5. [ivan@fedora23 PowerDNS-Admin]$ `source ./flask/bin/activate`
6. (flask)[ivan@fedora23 PowerDNS-Admin]$ `pip install -r requirements.txt`
7. (flask)[ivan@fedora23 PowerDNS-Admin]$ `cp config_template.py config.py`
8. (flask)[ivan@fedora23 PowerDNS-Admin]$ `vim config.py` or use your favorite editor
  * The most important options to change in ``config.py`` are
  * `PORT = 9393` defines port number on which PowerDNS-Admin will run on
  * `SQLALCHEMY_DATABASE_URI = 'mysql://root:123456@192.168.59.103/pdns'` defines the connection to your database
    * replace `root` with your database username, if you followed the preparation guide this will be `pdnsadminuser`
    * replace `123456` with your database password, if you followed the preparation guide this will be `p4ssw0rd`
    * replace `192.168.59.103` with your database hostname or IP address
    * replace `pdns` with your database name, if you followed the preparation guide this will be `powerdnsadmin`
  * `PDNS_STATS_URL = http://172.16.214.131:8081` defines where your PowerDNS server API can be located
  * `PDNS_API_KEY = 'you never know'` defines your PowerDNS API key
    * This need to be the same as the `experimental-api-key` setting in your PowerDNS `pdns.conf` file
9. (flask)[ivan@fedora23 PowerDNS-Admin]$ `./create_db.py`
10. (flask)[ivan@fedora23 PowerDNS-Admin]$ `./run.py`

### Creating the first user
PowerDNS-Admin does not come with an Administrator user built in, the first created user will become an Administrator automatically.

1. Open http://127.0.0.1:9393 (or your server address) in your browser

  ![Index](images/webui/index.jpg?raw=true)
2. Click `Create an  account`
3. Fill in the form and hit Submit

  ![Create an account](images/webui/create.jpg?raw=true)
4. Sign in as the new Administrator user

  ![Login](images/webui/login.jpg?raw=true)