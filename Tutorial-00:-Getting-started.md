# Getting started

## Environment
* Python 2.7 (If the environment that works of Fabric, perhaps you can use Fabkit.)
* Development environment is Ubuntu14. And test in Ubuntu14, CentOS7.

## Setup
``` bash
# Prepare repository for workspace.
# If you already have repository on git remote services (e.g. github), clone repository.
$ git clone https://github.com/hoge/fabkit-repo.git
# If you don't have repository, make directory.
$ mkdir fabkit-repo

# Clone fabkit as fabfile in repository
$ cd fabkit-repo
$ git clone https://github.com/fabrickit/fabkit.git fabfile

# Install requirement packages
$ sudo virtualenv /opt/fabkit
$ sudo /opt/fabkit/bin/pip install -r fabfile/requirements.txt
$ sudo ln -s /opt/fabkit/bin/fab /usr/bin

# Install expect if centos
$ sudo yum install expect

# Install expect if ubuntu
$ sudo apt-get install expect

# Run first fab
# if there are not the required directory, these are automatically created.
$ fab -l
"/home/owner/fabkit-repo/storage" is created.
"/home/owner/fabkit-repo/databag" is created.
"/home/owner/fabkit-repo/storage/log" is created.
"/home/owner/fabkit-repo/storage/tmp" is created.
"/home/owner/fabkit-repo/nodes" is created.
"/home/owner/fabkit-repo/fabscript" is created.
"/home/owner/fabkit-repo/fabscript/__init__.py is created."
"/home/owner/fabkit-repo/fablib" is created.
"/home/owner/fabkit-repo/fablib/__init__.py is created."
Available commands:

    check        Run task function that begins with check of fabscript.
    databag      Set key-value to databag, or show value or list.
    doc          Dump docs, or show doc of task.
    genconfig    Generate config.
    manage       Run task function that match input pattern of fabscript.
    node         Load node and cluster from yaml files in node_dir.
    runserver    Run fab server. this is not implement.
    setup        Run task function that begins with setup of fabscript.
    sync_fablib  Sync fablib.
    test         Test tasks.

# create fabfile.ini(config file)
$ fab genconfig:fabfile.ini
# show config file
$ cat fabfile.ini
...
```

End to setup.


## Setup WebApp(option)
WebApp provide browsing results of setup.  
This is using Django.
``` bash
# start mysql server
$ sudo apt-get install mysql-server
$ sudo service mysql start
$ mysql -uroot -e "
CREATE DATABASE IF NOT EXISTS fabkit;
CREATE DATABASE IF NOT EXISTS fabkit_web;
GRANT ALL PRIVILEGES ON fabkit.* TO fabkit@localhost IDENTIFIED BY 'fabkit';
GRANT ALL PRIVILEGES ON fabkit_web.* TO fabkit@localhost IDENTIFIED BY 'fabkit';
"

$ cd fabkit-repo

# set database info for agent
$ vim fabfile.ini
[database]
> connection = mysql+pymysql://fabkit:fabkit@localhost:3306/fabkit

# set database info for webapp
$ cp fabfile/etc/local_settings.py.sample ./local_settings.py
$ vim local_settings.py
> DATABASES = {
>     'default': {
>         'ENGINE': 'django.db.backends.mysql',
>         'NAME': 'fabkit_web',
>         'USER': 'fabkit',
>         'PASSWORD': 'fabkit',
>         'HOST': 'localhost',
>         'PORT': '3306',
>     }
> }

# Sync db
$ fab sync_db:all

# Run webserver for test
$ /opt/fabkit/bin/python manage.py runserver 0.0.0.0:8080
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