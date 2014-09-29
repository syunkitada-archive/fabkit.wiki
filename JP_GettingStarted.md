# Getting started

## 動作環境
* CentOS (開発で利用しています、他のLinuxでも利用できるかもしれない）
* Fabric==1.10.0 (開発で利用しています、他のVersionでも利用できるかもしれない)
* chefdk-0.2.2-1 (オプション、Chefを利用する場合、他のVersionでも利用できるかもしれない）

## セットアップ
``` bash
# install fabric
$ sudo pip install fabric

# create repository directory
$ mkdir hogerepo && cd hogerepo

# clone chefric to fabfile
$ git clone https://github.com/syunkitada/chefric.git fabfile

# prepare setting file
$ cp fabfile/examples/fabfile.ini ./

# run fabric command
$ fab -l

"/home/owner/testrepo/storage" is not exists. do you want to create? (y/n) y
"/home/owner/testrepo/storage" is created.

"/home/owner/testrepo/storage/log" is not exists. do you want to create? (y/n) y
"/home/owner/testrepo/storage/log" is created.

"/home/owner/testrepo/nodes" is not exists. do you want to create? (y/n) y
"/home/owner/testrepo/nodes" is created.

"/home/owner/testrepo/fabscript" is not exists. do you want to create? (y/n) y
"/home/owner/testrepo/fabscript" is created.
"/home/owner/testrepo/fabscript/__init__.py is created."

"/home/owner/testrepo/fablib" is not exists. do you want to create? (y/n) y
"/home/owner/testrepo/fablib" is created.
"/home/owner/testrepo/fablib/__init__.py is created."
Available commands:

    check
    cook
    node
    nodechef
    test
```


## Chefのセットアップ（オプション)
Chefを利用するにはchefdkをインストールして、knifeコマンドを利用できる必要があります。  
chef-serverは、事前に用意されてるものとします。

### chef-dkのインストール
https://downloads.getchef.com/chef-dk/ からパッケージをダウンロードしてインストールします。

続いて、knifeコマンドを利用するためには、chef-serverへのユーザ登録と証明書の設定が必要です。

1. chef-serverからユーザ登録をすませ、証明書を発行してもらいます。
2. ~/.chefディレクトリを作成し、その中に以下のファイルを配置します。  
  * chef-validator.pem  
    chef-serverの/etc/chef-server/ に保存されているのをコピーしてきます。
  * [user name].pem  
    ユーザ登録した際に発行された証明書です。
  * knife.rb  
    以下のように、chef-validator.pem, [user name].pem, chef-serverのパスを記載した設定ファイルです。
``` ruby
USER = ENV["USER"]
HOME = ENV["HOME"]
node_name        USER
chef_server_url  "https://192.168.33.10"
client_key       "#{HOME}/.chef/#{USER}.pem"
validation_key   "#{HOME}/.chef/chef-validator.pem"
```
最後に、knifeコマンドが実行できることを確認できたら完了です。
```
$ knife user list
admin
hoge
```    