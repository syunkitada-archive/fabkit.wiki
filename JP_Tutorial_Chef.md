# Tutorial Chef

## ノードのbootstrap
### コマンド: fab chefnode:bootstrap,[host_pattern],[chef_option]
まずは通常のchefサーバと同様、ノードのセットアップをする必要があります。
``` bash
$ fab chefnode:bootstrap,localhost
[localhost] Executing task 'chefnode'
['localhost']

Are you sure you want to create above nodes? (y/n) y
[localhost] local: knife bootstrap localhost -x owner -N localhost --sudo
Connecting to localhost
localhost Starting first Chef Client run...
localhost [2014-09-29T11:48:40+00:00] WARN:
localhost * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
localhost SSL validation of HTTPS requests is disabled. HTTPS connections are still
localhost encrypted, but chef is not able to detect forged replies or man in the middle
localhost attacks.
localhost
localhost To fix this issue add an entry like this to your configuration file:
localhost
localhost ```
localhost   # Verify all HTTPS connections (recommended)
localhost   ssl_verify_mode :verify_peer
localhost
localhost To check your SSL configuration, or troubleshoot errors, you can use the
localhost `knife ssl check` command like so:
localhost
localhost ```
localhost   knife ssl check -c /etc/chef/client.rb
localhost ```
localhost
localhost * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
localhost
localhost Starting Chef Client, version 11.16.0
localhost Creating a new client identity for localhost using the validator key.
localhost resolving cookbooks for run list: []
localhost Synchronizing Cookbooks:
localhost Compiling Cookbooks...
localhost [2014-09-29T11:48:48+00:00] WARN: Node localhost has an empty run list.
localhost Converging 0 resources
localhost
localhost Running handlers:
localhost Running handlers complete
localhost Chef Client finished, 0/0 resources updated in 8.560067279 seconds

Done.

# 続いて、knifeコマンドにてrecipeを追加しておきます
$ knife node run_list add localhost "recipe[helloworld]"
localhost:
  run_list: recipe[helloworld]
```

## ノードの一覧表示
### コマンド: chefnode:[host_pattern]
chefnodeで、chef-serverに登録されたノードを一覧表示します。  
注意として、[host_pattern]はknifeコマンドの検索（ knife search node name:[host_pattern] ）で利用されるものです。  
``` bash
# chef-serverに登録した鯖
$ fab chefnode:*
[localhost] Executing task 'chefnode'
---------------------------------------
hostname  run_list
---------------------------------------
localhost [u'recipe[helloworld]']

Done.
```

## Cookbookの作成
```
$ mkdir cookbooks

# create sample cookbook
$ knife cookbook create helloworld -o cookbooks
$ echo 'log "Hello World"' >> cookbooks/helloworld/recipes/default.rb

$ knife cookbook upload helloworld -o cookbooks/
```

## Cookbookの適用
### コマンド: chefnode:[host_pattern] cook
chefnodeで指定したノードでchef-clientを実行します。
```
$ fab chefnode:localhost cook
[localhost] Executing task 'chefnode'
---------------------------------------
hostname  run_list
---------------------------------------
localhost [u'recipe[helloworld]']

Are you sure you want to run task on above nodes? (y/n) y
Enter your password.

[localhost] sudo: hostname
[localhost] out: 192.168.33.10
[localhost] out:
...
[localhost] out:
[localhost] out: Starting Chef Client, version 11.16.0
[localhost] out: resolving cookbooks for run list: ["helloworld"]
[localhost] out: Synchronizing Cookbooks:
[localhost] out:   - helloworld
[localhost] out: Compiling Cookbooks...
[localhost] out: Converging 1 resources
[localhost] out: Recipe: helloworld::default
[localhost] out:   * log[Hello World] action write
[localhost] out:
[localhost] out:
[localhost] out: Running handlers:
[localhost] out: Running handlers complete
[localhost] out: Chef Client finished, 1/1 resources updated in 7.727175729 seconds
[localhost] out:


Done.
Disconnecting from localhost... done.
```