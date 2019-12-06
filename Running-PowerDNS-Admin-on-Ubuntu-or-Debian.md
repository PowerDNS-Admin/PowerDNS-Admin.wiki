## Install required packages

**Install Python 3 devevelopment package**

```bash
sudo apt install python3-dev
```

**Install required packages for building python libraries from requirements.txt file**

```bash
sudo apt install -y libmysqlclient-dev libsasl2-dev libldap2-dev libssl-dev libxml2-dev libxslt1-dev libxmlsec1-dev libffi-dev pkg-config apt-transport-https virtualenv build-essential
```

_**Note:**_ I am using MySQL Comunity server as the database backend. So `libmysqlclient-dev` is required. For MariaDB, and PostgreSQL the required package will be difference.

**Install NodeJs**

```bash
curl -sL https://deb.nodesource.com/setup_10.x | bash -
apt install -y nodejs
```

**Install yarn to build asset files**

```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update -y
sudo apt install -y yarn
```

## Checkout source code and create virtualenv

```bash
git clone https://github.com/ngoduykhanh/PowerDNS-Admin.git /opt/web/powerdns-admin
cd /opt/web/powerdns-admin
virtualenv -p python3 flask
```

Activate your python3 environment and install libraries:

```bash
source ./flask/bin/activate
pip install -r requirements.txt
```

_**Note:**_ Please adjust `/opt/web/powerdns-admin` to your local web application directory

## Running PowerDNS-Admin

Before running PowerDNS-Admin, make sure you have `config.py` available. You can clone it from `config_template.py` and adjust the database connection string.

Once you your `config.py` is ready. Create the database schema by running commands:

```bash
export FLASK_APP=powerdnsadmin/__init__.py
flask db upgrade
```

Also, we should generate asset files:

```bash
yarn install --pure-lockfile
flask assets build
```

Now you can run PowerDNS-Admin by command

```bash
./run.py
```

Open your web browser and go to `http://localhost:9191` to visit PowerDNS-Admin web interface. Register a user. The first user will be in the Administrator role.

This is good for testing, but for production usage, you should use gunicorn or uwsgi. See [Running PowerDNS Admin with Systemd, Gunicorn and Nginx](https://github.com/ngoduykhanh/PowerDNS-Admin/wiki/Running-PowerDNS-Admin-with-Systemd,-Gunicorn--and--Nginx) for instructions.