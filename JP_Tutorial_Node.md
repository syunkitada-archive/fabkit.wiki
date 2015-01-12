# Tutorial Node

fabkitでは、セットアップ対象のサーバをノード(node)と呼び、  
はじめに、セットアップ対象のノードを定義する必要があります。

## ノードの作成
### コマンド: fab node:create,[hostname_pattern]
### 例1: localhostノードの作成
まずは、localhostノードを作成してみます。
``` bash
$ fab node:create,localhost
[localhost] Executing task 'node'
('localhost', [])

Are you sure you want to create above nodes? (y/n) y
---------------------------------------
host      fabruns
---------------------------------------
localhost []

Done.

# また、nodeの作成時に、faburuns（セットアップで利用するスクリプト）を設定することができます
$ fab node:create,localhost,fabruns,helloworld.hello
[localhost] Executing task 'node'
('localhost', [])

Are you sure you want to create above nodes? (y/n) y
---------------------------------------
host      fabruns
---------------------------------------
localhost ['helloworld.hello']

# また、nodeはディレクトリによってクラスタ化して管理することができます。
# 例えば、すでにlocalhostが定義されてあっても、以下の様のtestクラスタにlocalhostを定義できます。
# 基本的に、ノードはクラスタ管理することをおすすめします。（ノードが増えてきた時にパフォーマンスが劣化したり、検索の手間が増えるため）
# 一クラスタ1000ノード以下を目安としてください。（PCのスペック次第でもっといけるかも）
$ fab node:create,test/localhost,fabruns,helloworld.test
[localhost] Executing task 'node'
('test/localhost', [])

Are you sure you want to create above nodes? (y/n) y
--------------------------------------------
host           fabruns
--------------------------------------------
test/localhost ['helloworld.test']
```

### 例2: 複数のノードをまとめて作成
[hostname_pattern]には、以下のようなルールで複数のホスト名に展開することができます。  
また、展開に利用された文字列は、fabrunsの設定時に参照することができます。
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
$ fab node:create,test/[aaa+bbb]host,fabruns,helloworld/hello_{0}
[localhost] Executing task 'node'
('test/aaahost', ['aaa'])
('test/bbbhost', ['bbb'])

Are you sure you want to create above nodes? (y/n) y
------------------------------------------
host         fabruns
------------------------------------------
test/aaahost ['helloworld/hello_aaa']
test/bbbhost ['helloworld/hello_bbb']
```

### ノードデータの保存先
作成されたノードは、nodesディレクトリにyaml形式で保存されます。
ノードの定義は、このyamlファイルを直接編集してもかまいません。
``` bash
$ find nodes/
nodes/
nodes/localhost.yaml
nodes/test
nodes/test/localhost.yaml
nodes/test/bbbhost.yaml
nodes/test/aaahost.yaml
```


## ノードの一覧表示
### コマンド: fab node:[hostname_pattern]
作成済みのノードを一覧表示します。
また、[host_pattern]には、ノードの作成で説明した展開に加えて*（ワイルドカード）が利用できます。
``` bash
$ fab node:*
[localhost] Executing task 'node'
---------------------------------------
host      fabruns
---------------------------------------
localhost ['helloworld.hello']

# また、この検索はクラスタを再帰的に検索しないので、正しくクラスタを指定してください
$ fab node:test/*
[localhost] Executing task 'node'
--------------------------------------------
host           fabruns
--------------------------------------------
test/aaahost   ['helloworld/hello_aaa']
test/bbbhost   ['helloworld/hello_bbb']
test/localhost ['helloworld.test']
```


## ノードの削除
### コマンド: fab node:remove:[hostname_pattern]
以下のように、不要なノードは削除します。
``` bash
$ fab node:remove,test/[aaa+bbb]*
[localhost] Executing task 'node'
test/aaahost
test/bbbhost

Are you sure you want to remove above nodes? (y/n) y
test/aaahost removed.
test/bbbhost removed.

$ fab node:test/*
[localhost] Executing task 'node'
--------------------------------------------
host           fabruns
--------------------------------------------
test/localhost ['helloworld.test']
```