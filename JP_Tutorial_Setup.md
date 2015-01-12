# Tutorial Setup

## fabscriptの作成
``` bash
# fabscriptはpythonのモジュールです
# また、セットアップで利用するモジュールにはsetup関数を定義しておきます
$ mkdir fabscript/helloworld
$ touch fabscript/helloworld/__init__.py
$ vim fabscript/helloworld/hello.py
---------------------------------------------
# coding: utf-8

from lib.api import sudo


def setup():
    sudo('echo "helloworld" > /etc/motd')
---------------------------------------------


# nodeにfabscriptを登録します
$ fab node:create,hello/localhost,fabruns,helloworld.hello
[localhost] Executing task 'node'
('hello/localhost', [])

Are you sure you want to create above nodes? (y/n) y
---------------------------------------------
host            fabruns
---------------------------------------------
hello/localhost ['helloworld.hello']

# setupを実行すると、登録されたfabscriptのsetup関数を実行します
$ fab node:hello/* setup
[localhost] Executing task 'node'
---------------------------------------------
host            fabruns
---------------------------------------------
hello/localhost ['helloworld.hello']

Are you sure you want to run task on above nodes? (y/n) y
[localhost] Executing task 'setup'
...
[localhost] sudo: echo "helloworld" > /etc/motd

Done.

$ cat /etc/motd
helloworld

```

## 他のfabscriptのインポート
fabscriptはただのpythonモジュールなのでインポートすることでsetupを継承したりオーバーライドできます。  
また、setupタスクは、setupで始まる関数を名前順で実行しているだけなので、部分的にsetupをオーバライドして処理を変更したりできます。
```
$ vim fabscript/helloworld/common.py
---------------------------------------------
# coding: utf-8

from lib.api import sudo


def setup():
    sudo('echo "common start" > /etc/motd')


def setup_mid():
    sudo('echo "common mid" >> /etc/motd')


def setup_zz():
    sudo('echo "common end" >> /etc/motd')
---------------------------------------------

$ vim fabscript/helloworld/hello.py
---------------------------------------------
# coding: utf-8

from lib.api import sudo
from common import *  # noqa


def setup_hello():
    sudo('echo "helloworld" >> /etc/motd')


def setup_mid():
    sudo('echo "helloworld mid" >> /etc/motd')
---------------------------------------------

$ fab node:hello/* setup
[localhost] Executing task 'node'
---------------------------------------------
host            fabruns
---------------------------------------------
hello/localhost ['helloworld.hello']

Are you sure you want to run task on above nodes? (y/n)
...
[localhost] sudo: echo "common start" > /etc/motd
[localhost] sudo: echo "helloworld" >> /etc/motd
[localhost] sudo: echo "helloworld mid" >> /etc/motd
[localhost] sudo: echo "common end" >> /etc/motd
[localhost] run: uptime
[localhost] out:  23:13:38 up  3:04,  2 users,  load average: 0.20, 0.11, 0.02
[localhost] out:

Done.

$ cat /etc/motd
common start
helloworld
helloworld mid
common end
```


## check機能
checkと先頭につく関数を定義しておくことで、セットアップ時にcheckが実行されます
```
$ vim fabscript/helloworld/common.py
---------------------------------------------
# coding: utf-8

from lib.api import sudo, run


def setup():
    sudo('echo "common start" > /etc/motd')


def setup_mid():
    sudo('echo "common mid" >> /etc/motd')


def setup_zz():
    sudo('echo "common end" >> /etc/motd')


def check():
    result = run('cat /etc/motd')
    if result.find('common') != -1:
        retur find    [B]
    else:     finally [S]
        return 1
---------------------------------------------


$ vim fabscript/helloworld/hello.py
---------------------------------------------
# coding: utf-8

from lib.api import sudo, run
from common import *  # noqa


def setup_hello():
    sudo('echo "helloworld" >> /etc/motd')


def setup_mid():
    sudo('echo "helloworld mid" >> /etc/motd')


def check_hello():
    result = run('cat /etc/motd')
    if result.find('helloworld') != -1:
        return 0
    else:
        return 1
---------------------------------------------


$ fab node:hello/* setup
[localhost] Executing task 'node'
---------------------------------------------
host            fabruns
---------------------------------------------
hello/localhost ['helloworld.hello']

Are you sure you want to run task on above nodes? (y/n)
...
[localhost] sudo: echo "common start" > /etc/motd
[localhost] sudo: echo "helloworld" >> /etc/motd
[localhost] sudo: echo "helloworld mid" >> /etc/motd
[localhost] sudo: echo "common end" >> /etc/motd
[localhost] run: uptime
[localhost] out:  23:16:50 up  3:07,  2 users,  load average: 0.08, 0.07, 0.01
[localhost] out:

[localhost] run: cat /etc/motd
[localhost] out: common start
[localhost] out: helloworld
[localhost] out: helloworld mid
[localhost] out: common end
[localhost] out:

[localhost] run: cat /etc/motd
[localhost] out: common start
[localhost] out: helloworld
[localhost] out: helloworld mid
[localhost] out: common end
[localhost] out:


# また、checkは単体でも実行できます
$ fab node:hello/* check
[localhost] Executing task 'node'
---------------------------------------------
host            fabruns
---------------------------------------------
hello/localhost ['helloworld.hello']

Are you sure you want to run task on above nodes? (y/n) y
[localhost] run: cat /etc/motd
[localhost] out: common start
[localhost] out: helloworld
[localhost] out: helloworld mid
[localhost] out: common end
[localhost] out:

[localhost] run: cat /etc/motd
[localhost] out: common start
[localhost] out: helloworld
[localhost] out: helloworld mid
[localhost] out: common end
[localhost] out:
```


