```
NOTE: If you are logged in as User and not root, add "sudo", or get root by sudo su.
      Normally under centos you are anyway mostly root.
```
<br>

**Remove old Python 3.4**<br>
**(If you had it installed because of older instructions)**<br>
```
$ yum remove python34*
$ yum autoremove
```
<br>

## Install required packages
**Install needed repositorys:**<br>
```
$ yum install epel-release
$ yum install https://centos7.iuscommunity.org/ius-release.rpm
```

**Install Python 3.6 and tools**
```
$ yum install python36u python36u-devel python36u-pip
$ pip3.6 install -U pip
$ pip install -U virtualenv
$ rm -f /usr/bin/python3 && ln -s /usr/bin/python3.6 /usr/bin/python3
```

**Install required packages for building python libraries from requirements.txt file**
```
--> If you use MariaDB ( from MariaDB "upstream" repositorys (10.x) )
$ yum install gcc MariaDB-devel MariaDB-shared openldap-devel xmlsec1-devel xmlsec1-openssl libtool-ltdl-devel

--> Otherwise ( If you use default Centos mariadb (5.5) )
$ yum install gcc mariadb-devel openldap-devel xmlsec1-devel xmlsec1-openssl libtool-ltdl-devel

--> NOTE: I am using MySQL Comunity server as the database backend.
          So `mysql-community-devel` is required. For MariaDB,
          and PostgreSQL the required package will be different.
```

**Install yarn to build asset files + Nodejs 10**
```
$ curl -sL https://rpm.nodesource.com/setup_10.x | bash -
$ curl -sL https://dl.yarnpkg.com/rpm/yarn.repo -o /etc/yum.repos.d/yarn.repo
$ yum install yarn
```
<br>

## Checkout source code and create virtualenv
```
--> NOTE: Please adjust `/opt/web/powerdns-admin` to your local web application directory

$ git clone https://github.com/ngoduykhanh/PowerDNS-Admin.git /opt/web/powerdns-admin
$ cd /opt/web/powerdns-admin
$ virtualenv -p python3 flask
```

Activate your python3 environment and install libraries:
```
$ . ./flask/bin/activate
(flask) [khanh@localhost powerdns-admin] pip install python-dotenv
(flask) [khanh@localhost powerdns-admin] pip install -r requirements.txt
```
<br>

## Running PowerDNS-Admin

**Before running PowerDNS-Admin, make sure you have `config.py` available.**<br>
You can clone it from `config_template.py` and adjust the database connection string.

There are required config:
* DB connection information
* PNDS API service endpoint and API key

**Once you your `config.py` is ready. Create the database schema by running:**
```
(flask) [khanh@localhost powerdns-admin] export FLASK_APP=app/__init__.py
(flask) [khanh@localhost powerdns-admin] flask db upgrade
```

**Also, we should generate asset files:**
```
(flask) [khanh@localhost powerdns-admin] yarn install --pure-lockfile
(flask) [khanh@localhost powerdns-admin] flask assets build
```

**Now you can run PowerDNS-Admin by command:**
```
(flask) [khanh@localhost powerdns-admin] ./run.py
```

Open your web browser and access to `http://localhost:9191` to visit PowerDNS-Admin web interface. Register an user. The first user will be in Administrator role.

At the first time you login into the PDA UI, you will be redirected to setting page to configure the PDNS API information.

_**Note:**_ For production environment, i would recommend you to run PowerDNS-Admin with gunicorn or uwsgi instead of flask's built-in web server, take a look at WIKI page to see how to configure them.