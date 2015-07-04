# Getting started

## Environment
* Python 2.6, 2.7 (If the environment that works of Fabric, perhaps you can use Fabkit.)
* Development environment is Windows 7. And simple test in Cent OS.

## Setup
``` bash
# Make repository directory for setup.
$ mkdir fabkit-repo && cd fabkit-repo

# Clone fabkit as fabfile
$ git clone https://github.com/fabrickit/fabkit.git fabfile

# Copy setting file from examples directory
$ cp fabfile/examples/fabfile.ini ./

# Install requirement packages
$ sudo pip install -r fabfile/requirements.txt

# Install expect if centos
$ sudo yum install expect

# Install expect if ubuntu
$ sudo apt-get install expect

$ ls
fabfile/  fabfile.ini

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

    check    Run task function that begins with check of fabscript.
    databag  Set key-value to databag, or show value or list.
    doc      Dump docs, or show doc of task.
    manage   Run task function that match input pattern of fabscript.
    node     Load node and cluster from yaml files in node_dir.
    setup    Run task function that begins with setup of fabscript.
    test     Test tasks.

```
End to setup.


## Setup WebApp (Option)
WebApp provide browsing results of setup.  
This is using Django.
``` bash
# Sync db, and you should create superuser to login webapp.
$ cd fabfile/core/webapp/
$ ./manage.py syncdb
Creating tables ...
...

You just installed Django's auth system, which means you don't have any superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'hoge'):
Email address:
Password:
Password (again):
Superuser created successfully.
Installing custom SQL ...
Installing indexes ...
Installed 0 object(s) from 0 fixture(s)

# Run development server
$ ./fabfile/examples/runserver.sh `hostname`:8080

# Run apache server (example centos)
$ sudo yum install httpd mod_wsgi -y

$ sudo mkdir -p /opt/fabkit/repo
$ sudo ln -s $HOME/fabkit-repo /opt/fabkit/repo/$USER
$ sudo chmod 701 $HOME
$ sudo chown -R apache:apache db.sqlite3

$ sudo cp fabfile/examples/httpd_vhost.conf /etc/httpd/conf.d/
$ sudo cp fabfile/examples/fabkit.wsgi /opt/fabkit/repo/owner/
$ sudo vim /etc/httpd/conf.d/
... change path, and etc..
$ sudo vim /opt/fabkit/repo/owner/fabkit.wsgi
... change path, and etc..
$ sudo service httpd restart
```
End to setup webapp.