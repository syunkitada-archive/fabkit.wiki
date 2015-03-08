# Tutrial1: Hello World

## helloworld
```
$ mkdir nodes/cluster1

$ vim nodes/cluster1/data.yml
node_map:
  helloworld:
    hosts:
      - localhost
    fabruns: [helloworld/hello]

$ mkdir fabscript/helloworld
$ touch fabscript/helloworld/__init__.py
$ sudo vim fabscript/helloworld/hello.py
---------------------------------------------------------
from fabkit import task, run


@task
def setup():
    run('hostname')
    print 'helloworld'
---------------------------------------------------------

$ fab node:cluster1/
[localhost] Executing task 'node'
---------------------------------------------------------
cluster  host      fabscript
---------------------------------------------------------
cluster1 localhost helloworld/hello: 0 > 0

Done.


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