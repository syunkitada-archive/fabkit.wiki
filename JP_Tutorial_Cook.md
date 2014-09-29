# Tutorial Cook

## fabscriptの作成

cookコマンドは、nodeコマンドで指定したノードを対象に、そのノードに登録してあるfab_run_listのスクリプト（fabscript)を順に実行していきます。

cookコマンドを実行する前に、fabscriptを作成しましょう。
先に説明しておきますが、fabscriptはpythonモジュールです。  
そして、今回作成するhelloworldはfabscriptのサブモジュールとして定義します。
``` bash
# fabscriptはfabscriptディレクトリの中に作成していきます
$ cd fabscript

$ ls
__init__.py  __init__.pyc

# __init__.pyを編集して、helloworldモジュールを読み込むようにします。
$ vim __init__.py
# coding: utf-8

import helloworld  # noqa

# helloworldモジュールを作成し、helloタスクを定義します（fabricのタスクです）
$ mkdir helloworld

$ vim helloworld/__init__.py
# coding: utf-8

from fabric.api import task
from lib.api import run


@task
def hello():
    print 'helloworld'
    run('echo "helloworld"')

    return 0

# また、これはfabricのタスクでもあるので、fabコマンドからの通常呼び出しも可能です
$ fab -l
Available commands:

    check
    cook
    node
    nodechef
    test
    run.helloworld.hello
```

## cookの実行
前章の[ノードの編集](/syunkitada/chefric/wiki/JP_Tutorial_Node#ノードの編集)で、helloworld.helloのタスクを登録済みとして話を進めます。

以下のように、ノードを指定したあとにcookを実行することでhelloworld.helloタスクを実行することができます。
``` bash
$ fab node:localhost cook
[localhost] Executing task 'node'
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost [u'helloworld.hello']

Are you sure you want to run task on above nodes? (y/n) y
Enter your password.

[localhost] sudo: hostname
[localhost] out: 192.168.33.10
[localhost] out:

[localhost] Executing task 'cook'
[localhost] run: uptime
[localhost] out:  10:04:10 up  7:48,  2 users,  load average: 0.10, 0.02, 0.01
[localhost] out:

helloworld
[localhost] run: echo "helloworld"
[localhost] out: helloworld
[localhost] out:


Done.
Disconnecting from localhost... done.
```

## checkの実行
checkコマンドは、ノードのcheckを行います。  
直前にノードを指定している場合は、そのノードのチェックスクリプトを実行します。
また、単にcheckだけ実行した場合は、既存のログを参照してエラーがないかを探します。

以下は、その例です。

``` bash
# 存在しないノードを作成してみます
$ fab node:create,nonehost
[localhost] Executing task 'node'
['nonehost']

Are you sure you want to create above nodes? (y/n) y
--------------------------------------
hostname fab_run_list
--------------------------------------
nonehost []

Done.

# すべてのノードをcheckします
# この時点では、どのノードがエラーを発生しているのかは表示されません（エラーをログに書き込むだけ）
$ fab node:* check
[localhost] Executing task 'node'
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost [u'helloworld.hello']
nonehost  []

Are you sure you want to run task on above nodes? (y/n) y
[nonehost] Executing task 'check'
[localhost] Executing task 'check'
[localhost] run: uptime
[localhost] out:  10:12:08 up  7:56,  2 users,  load average: 0.02, 0.01, 0.00
[localhost] out:


Done.

# 単にcheckを実行すると、ログを参照してエラーが発生しているノードを表示します
$ fab check
nonehost                                 ['ssh": "failed']

Done.
```

補足として、cookのコンソール出力とcheckのコンソール出力を見ると気づくかもしれませんが、実はcookを実行する前にcheckを実行しており、問題がない場合のみfabscriptを実行しています。