# Tutorial Node

chefricでは、セットアップ対象のサーバをノード(node)と呼び、  
はじめに、セットアップ対象のノードを定義する必要があります。

## ノードの作成
### コマンド: fab node:create,[hostname_pattern]
### 例1: localhostノードの作成
まずは、localhostノードを作成してみます。
``` bash
$ fab node:create,localhost
[localhost] Executing task 'node'
['localhost']

Are you sure you want to create above nodes? (y/n) y
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost []

Done.
```
### 例2: 複数のノードをまとめて作成
[hostname_pattern]には、以下のようなルールで複数のホスト名に展開することができます。
* 連番の展開  
  localhost[0-5]  
  > ['localhost0', 'localhost1', 'localhost2', 'localhost3', 'localhost4', 'localhost5']
* OR展開  
  localhost[0+9]  
  > ['localhost0', 'localhost9']
* 連番とORの組み合わせ  
  localhost[0+9-11]  
  > ['localhost0', 'localhost09', 'localhost10', 'localhost11']
* 2重展開  
  localhost.[hoge+piyo][0-2]  
  > ['localhost.hoge0', 'localhost.hoge1', 'localhost.hoge2', 'localhost.piyo0', 'localhost.piyo1', 'localhost.piyo2']


ためしに、以下のように複数のノードを作成してみましょう。
``` bash
$ fab node:create,localhost[0-5]
[localhost] Executing task 'node'
['localhost0', 'localhost1', 'localhost2', 'localhost3', 'localhost4', 'localhost5']

Are you sure you want to create above nodes? (y/n) y
----------------------------------------
hostname   fab_run_list
----------------------------------------
localhost0 []
localhost1 []
localhost2 []
localhost3 []
localhost4 []
localhost5 []

Done.
```

### ノードデータの保存先
作成されたノードは、nodesディレクトリにjson形式で保存されます。
``` bash
$ ls nodes/
localhost0.json  localhost2.json  localhost4.json  localhost.json
localhost1.json  localhost3.json  localhost5.json
```

### ノードのクラスタ管理
クラスタ単位でノードを管理したい場合などは、以下のようにしてディレクトリの階層を掘って管理することもできます。
``` bash
$ fab node:create,hoge/localhost[0-5]
[localhost] Executing task 'node'
['hoge/localhost0', 'hoge/localhost1', 'hoge/localhost2', 'hoge/localhost3', 'hoge/localhost4', 'hoge/localhost5']

Are you sure you want to create above nodes? (y/n) y
---------------------------------------------
hostname        fab_run_list
---------------------------------------------
hoge/localhost0 []
hoge/localhost1 []
hoge/localhost2 []
hoge/localhost3 []
hoge/localhost4 []
hoge/localhost5 []

Done.

$ ls nodes/
hoge/            localhost1.json  localhost3.json  localhost5.json
localhost0.json  localhost2.json  localhost4.json  localhost.json

$ ls nodes/hoge
localhost0.json  localhost2.json  localhost4.json
localhost1.json  localhost3.json  localhost5.json
```


## ノードの編集
### コマンド: fab node:create,[hostname_pattern]
作成されたノードは、以下のようにkeyを編集することができます。  
また、この編集は[hostname_pattern]で展開されたノードすべてを対象に編集することに注意してください。  
もちろん、jsonファイルを直接編集してもいいです。
``` bash
$ fab node:edit,localhost
[localhost] Executing task 'node'
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost []


Edit above nodes.
Enter key: fab_run_list
Enter value: ["helloworld.hello"]]
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost ["helloworld.hello"]]

Done.
```
上記の例では、fab_run_listと呼ばれるキーに ["helloworld.hello"]を設定しています。  
fab_run_listとは、このノードが実行するfabscriptのリストです。  
fabscriptとは、このノードをセットアップするためのユーザスクリプトで、詳細については後で説明します。

## ノードの一覧表示
### コマンド: fab node:[hostname_pattern]
作成済みのノードを一覧表示します。
また、[host_pattern]には、ノードの作成で説明した展開に加えて*（ワイルドカード）が利用できます。
``` bash
$ fab node:*[0-5]                                                                          
[localhost] Executing task 'node'
----------------------------------------
hostname   fab_run_list
----------------------------------------
localhost0 []
localhost1 []
localhost2 []
localhost3 []
localhost4 []
localhost5 []

Done.

# [hostname_pattern]を省略すると自動的に*として解釈してノードの一覧を表示します
$ fab node
[localhost] Executing task 'node'
----------------------------------------
hostname   fab_run_list
----------------------------------------
localhost  ["helloworld.hello"]]
localhost0 []
localhost1 []
localhost2 []
localhost3 []
localhost4 []
localhost5 []

Done.

# ディレクトリをたどった検索はしないので、ディレクトリを掘っている場合は正しく指定する必要があります
$ fab node:hoge/*
[localhost] Executing task 'node'
---------------------------------------------
hostname        fab_run_list
---------------------------------------------
hoge/localhost0 []
hoge/localhost1 []
hoge/localhost2 []
hoge/localhost3 []
hoge/localhost4 []
hoge/localhost5 []

Done.

# 詳細表示したい場合は、以下のようにvオプションを入れます
$ fab node:localhost,v
[localhost] Executing task 'node'
-------------------------------------------------------------------------------------
host_info     : localhost() ssh:
uptime        :
fab_run_list  : ["helloworld.hello"]
last_fabcooks : []
last_check    :
-------------------------------------------------------------------------------------
```

## ノードの削除
### コマンド: fab node:remove:[hostname_pattern]
以下のように、不要なノードは削除します。
``` bash
$ fab node:remove,localhost[0-9]
[localhost] Executing task 'node'
set(['localhost5', 'localhost4', 'localhost3', 'localhost2', 'localhost1', 'localhost0'])

Are you sure you want to remove above nodes? (y/n) y
localhost[0-9] removed.

Done.

$ fab node
[localhost] Executing task 'node'
---------------------------------------
hostname  fab_run_list
---------------------------------------
localhost ["helloworld.hello"]

Done.
```