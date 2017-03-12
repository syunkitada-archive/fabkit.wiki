# Getting started

## Environment
* Python 2.7 (If the environment that works of Fabric, perhaps you can use Fabkit.)
* Development environment is Ubuntu14. And test in Ubuntu14, CentOS7.

## Setup by manual
``` bash
# Install expect if Centos
$ sudo yum install -y expect easy_install git gcc python-devel openssl-devel

# Install expect if Ubuntu
$ sudo apt-get install -y expect git

# Install pip, and virtualenv
$ sudo easy_install pip; \
sudo pip install virtualenv;

$ mkdir fabkit-repo; \
cd fabkit-repo; \
git clone https://github.com/fabrickit/fabkit.git fabfile; \
sudo virtualenv /opt/fabkit; \
sudo /opt/fabkit/bin/pip install -r fabfile/requirements.txt; \
sudo ln /opt/fabkit/bin/fab /usr/bin/; \
fab genconfig:fabfile.ini; \
fab -l;
Available commands:

    agent          Run agent.
    agent_central  Run agent central.
    agent_manager  agent manager.
    check          Run task function that begins with check of fabscript.
    client         Download fabric-repo from swift, and run $ fab setup:local.
    databag        Set key-value to databag, or show value or list.
    doc            Dump docs, or show doc of task.
    genconfig      Generate config.
    job            Start Job.
    manage         Run task function that match input pattern of fabscript.
    node           Load node and cluster from yaml files in node_dir.
    runserver      Run fab server. this is not implement.
    setup          Run task function that begins with setup of fabscript.
    sync_db        Sync db.
    sync_fablib    Sync fablib.
    test           Test fabkit or fablib.
```

## Setup from tar(experimental)
``` bash
$ wget https://github.com/fabrickit/fabkit-repo/releases/download/0.1/centos_fabkit-repo.tar.gz
$ tar xzf centos7_fabkit-repo.tar.gz

$ cd fabkit-repo
$ sed -i "s/#\!\/tmp\/python27\/bin\/python2.7/#\!\/home\/`whoami`\/fabkit-repo\/.python27\/bin\/python2.7/g" .python27/bin/*

$ alias fab=~/fabkit-repo/.python27/bin/fab
```
End to setup.

## Setup WebApp(option)
WebApp provide browsing results of setup.  
This is using node, mysql, and Django.

### Setup node and npm.
``` bash
# If Centos
$ sudo yum install epel-release
$ sudo yum install nodejs npm

# If Ubuntu
$ apt-get install nodejs npm

# Install npm packages
$ sudo npm install -g coffee-script grunt-cli
```

### Setup mysql.
``` bash
# install mysql for centos7
$ sudo yum install -y mariadb-server
$ sudo systemctl start mariadb

# install mysql for ubuntu
$ sudo apt-get install -y mysql-server
$ sudo service mysql start

$ mysql -uroot -e "
CREATE DATABASE IF NOT EXISTS fabkit;
CREATE DATABASE IF NOT EXISTS fabkit_web;
GRANT ALL PRIVILEGES ON fabkit.* TO fabkit@localhost IDENTIFIED BY 'fabkit';
GRANT ALL PRIVILEGES ON fabkit_web.* TO fabkit@localhost IDENTIFIED BY 'fabkit';
"

$ cd fabkit-repo

# setting connection
$ grep '^connection = ' fabfile.ini || sed -i '/\[database\]/a connection = mysql+pymysql://fabkit:fabkit@localhost:3306/fabkit' fabfile.ini

$ cp fabfile/etc/local_settings.py.sample conf/local_settings.py

# Sync db
$ fab sync_db
```

### Setup webapp.
``` bash
# Run webserver for test
$ fab runserver
...
```
You can login webapp by user=admin, password=admin.

## Setup Agent(experimental option)
Agent require webapp.
Run agent at local.
``` bash
# Setup rabbitmq
$ sudo apt-get install rabbitmq-server
$ sudo service rabbitmq-server start

$ sudo nohup fab agent > /tmp/fabagent.log 2>&1 &
$ sudo nohup fab agent_central > /tmp/fabagent_central.log 2>&1 &

$ fab agent_manager:agent-list
testcluster
central: localhost: active
agent: localhost: active

$ fab agent_manager:agent-setup
```