## Install required packages
**Install epel repository**

`$ sudo yum install epel-release`

**Install Python 3.4 and tools**
```
$ sudo yum install python34 python34-devel python-pip -y
$ sudo pip install -U pip
$ sudo pip install -U virtualenv
```

**Install required packages for building python libraries from requirements.txt file**

` $ sudo yum install gcc mysql-community-devel openldap-devel xmlsec1-devel libtool-ltdl-devel -y`

_**Note:**_ I am using MySQL Comunity server as the database backend. So `mysql-community-devel` is required. For MariaDB, and PostgreSQL the required package will be difference.

**Install yarn to build asset files**

```
$ sudo curl -sL https://dl.yarnpkg.com/rpm/yarn.repo -o /etc/yum.repos.d/yarn.repo
$ sudo yum install yarn
```

## Checkout source code and create virtualenv

```
$ git clone https://github.com/ngoduykhanh/PowerDNS-Admin.git /opt/web/powerdns-admin
$ cd /opt/web/powerdns-admin
$ virtualenv -p python3 flask
```

Activate your python3 environment and install libraries:
```
$ . ./flask/bin/activate
(flask) [khanh@localhost powerdns-admin] pip install -r requirements.txt
```

_**Note:**_ Please adjust `/opt/web/powerdns-admin` to your local web application directory

## Running PowerDNS-Admin

Before running PowerDNS-Admin, make sure you have `config.py` available. You can clone it from `config_template.py` and adjust the configuration values.

There are required config:
* DB connection information
* PNDS API service endpoint and API key

Once you your `config.py` is ready. Create the database schema by running script

`(flask) [khanh@localhost powerdns-admin] export FLASK_APP=app/__init__.py`

`(flask) [khanh@localhost powerdns-admin] flask db init`

`(flask) [khanh@localhost powerdns-admin] flask db migrate -m "Init DB"`

`(flask) [khanh@localhost powerdns-admin] flask db upgrade`

Initialize default settings

`(flask) [khanh@localhost powerdns-admin] ./init_data.py`

Also, we should generate asset files:

`(flask) [khanh@localhost powerdns-admin] yarn install --pure-lockfile`

`(flask) [khanh@localhost powerdns-admin] flask assets build`

Now you can run PowerDNS-Admin by command

`(flask) [khanh@localhost powerdns-admin] ./run.py`

Open your web browser and access to `http://localhost:9191` to visit PowerDNS-Admin web interface. Register an user. The first user will be in Administrator role.

_**Note:**_ For production environment, i would recommend you to run PowerDNS-Admin with gunicorn or uwsgi instead of flask's built-in web server, take a look at WIKI page to see how to configure them.