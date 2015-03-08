# Tutrial 01: Hello World

## Define cluster and define node
Nodes and variables are managed in yaml files for each cluster.
``` bash
# Cluster is directory.
$ mkdir nodes/cluster1

# Create yaml files for define nodes and variables.
$ vim nodes/cluster1/data.yml
msg: hello world
node_map:
  helloworld:
    hosts:
      - localhost
    fabruns: [helloworld/hello]
```

## Create fabscript
fabscript is python module.
fabscript registered in the node's fabruns, and run during setup.
``` bash
# Create helloworld/hello fabscript.
$ mkdir fabscript/helloworld
$ touch fabscript/helloworld/__init__.py
$ sudo vim fabscript/helloworld/hello.py
from fabkit import task, run, env


@task
def setup():
    run('hostname')
    print env.cluster['msg']
```

## Setup nodes
``` bash
# Show nodes in cluster
$ fab node:cluster1/
[localhost] Executing task 'node'
---------------------------------------------------------
cluster  host      fabscript
---------------------------------------------------------
cluster1 localhost helloworld/hello: 0 > 0

Done.

# Setup nodes
$ fab node:cluster1/ setup
[localhost] Executing task 'node'
---------------------------------------------------------
cluster  host      fabscript
---------------------------------------------------------
cluster1 localhost helloworld/hello: 0 > 0

Are you sure you want to run task on above nodes? (y/n) y
Enter your password.

[localhost] sudo: hostname
[localhost] out: dev01.vagrant.mydns.jp
[localhost] out:

[localhost] Executing task 'setup'
[localhost] run: uptime
[localhost] out:  16:06:34 up 23:39,  2 users,  load average: 0.00, 0.00, 0.00
[localhost] out:

[localhost] sudo: t=/opt/fabkit && mkdir -p $t && chmod 775 $t && chown root:root $t
[localhost] sudo: t=/opt/fabkit/storage && mkdir -p $t && chmod 775 $t && chown root:root $t
[localhost] sudo: t=/opt/fabkit/storage/tmp && mkdir -p $t && chmod 777 $t && chown root:root $t
[localhost] run: hostname
[localhost] out: dev01.vagrant.mydns.jp
[localhost] out:

helloworld

Done.
Disconnecting from owner@localhost... done.
```