# Getting started

## 動作環境
* Python 2.6 以上の実行環境（setuptools, pipも含む）
  * 開発は、Windowsで行っており、Centでも簡単な実行テストを行っています。
  * 上記以外のOSでは実行テストはしていませんがFabricの動作する環境なら、おそらく利用できます。
* Fabric==1.10.0 （開発で利用しています、他のVersionでも利用はできるかもしれない）
* chefdk-0.2.2-1 （オプション、Chefを利用する場合に必要、他のVersionでも利用はできるかもしれない）

## セットアップ
``` bash
# セットアップファイル保存用のリポジトリを作成します
$ mkdir fabkit_repo
$ cd fabkit_repo

# fabkitをfabfileとしてダウンロードします
$ git clone https://github.com/syunkitada/fabkit.git fabfile

# 設定ファイルをexamplesからコピーしてくる
$ cp -r fabfile/examples/fabfile.ini fabfile/examples/.gitignore ./

# install fabric
$ sudo pip install -r fabfile/requirements.txt


# 最初のfabコマンドを実行
# fabコマンド実行時に必要なディレクトリがない場合にそれらを作成する必要があるため、プロンプトにyを入力して作成しましょう。
$ fab -l

"/home/owner/fabkit_repo/storage" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/storage" is created.

"/home/owner/fabkit_repo/databag" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/databag" is created.

"/home/owner/fabkit_repo/storage/log" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/storage/log" is created.

"/home/owner/fabkit_repo/storage/tmp" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/storage/tmp" is created.

"/home/owner/fabkit_repo/nodes" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/nodes" is created.

"/home/owner/fabkit_repo/fabscript" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/fabscript" is created.
"/home/owner/fabkit_repo/fabscript/__init__.py is created."

"/home/owner/fabkit_repo/fablib" is not exists.
Do you want to create? (y/n) y
"/home/owner/fabkit_repo/fablib" is created.
"/home/owner/fabkit_repo/fablib/__init__.py is created."
Available commands:

    _check
    _manage
    _setup
    check
    chefnode
    databag
    dump
    manage
    node
    setup
    test

# DBには、Djangoのモデルシステムを利用しているため、DBを初期化します。
# superusersは、Webからのログインに必要なので必ず作成してください。
$ ./fabfile/examples/syncdb.sh
+ pushd fabfile/core/webapp
~/fabkit_repo/fabfile/core/webapp ~/fabkit_repo
+ ./manage.py syncdb
Creating tables ...
Creating table django_admin_log
Creating table auth_permission
Creating table auth_group_permissions
Creating table auth_group
Creating table auth_user_groups
Creating table auth_user_user_permissions
Creating table auth_user
Creating table django_content_type
Creating table django_session
Creating table node_nodecluster
Creating table node_node
Creating table fabscript_fabscript

You just installed Django's auth system, which means you don't have any superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'owner'):
Email address:
Password:
Password (again):
Superuser created successfully.
Installing custom SQL ...
Installing indexes ...
Installed 0 object(s) from 0 fixture(s)
+ popd
~/fabkit_repo

# テストサーバの起動（サーバは起動しなくてもFabkitは利用できます）
# Webサーバは、基本的にセットアップ結果を閲覧するために利用されます。
$ ./fabfile/examples/runserver.sh
+ pushd fabfile/core/webapp
~/fabkit_repo/fabfile/core/webapp ~/fabkit_repo
++ hostname
+ ./manage.py runserver dev01.vagrant.mydns.jp:8888
Validating models...

0 errors found
January 12, 2015 - 16:51:09
Django version 1.6.8, using settings 'appconf.settings'
Starting development server at http://dev01.vagrant.mydns.jp:8888/
Quit the server with CONTROL-C.

# 本番サーバの起動（centosの場合）
# 以下のスクリプトにより、httpdサーバをセットアップし、Web UIへのアクセスが可能になります。
# 詳細はスクリプトを読んでください。
$ ./fabfile/examples/setup_httpd_for_centos.sh
....
+ sudo service httpd restart
Stopping httpd:                                            [  OK  ]
Starting httpd: [Mon Jan 12 09:15:31 2015] [warn] module wsgi_module is already loaded, skipping
httpd: Could not reliably determine the server's fully qualified domain name, using dev01.vagrant.mydns.jp for ServerName
                                                           [  OK  ]
+ sudo chkconfig httpd on
```
以上で、初期セットアップは完了です。

chefも利用したい場合には、以下のドキュメントも参考にセットアップを続けてください。

## Chefのセットアップ（オプション)
fabkitでchefを利用する場合は、間接的にknifeコマンドを叩いているので、fabkitの環境にchefdkをインストールする必要があります。

### chef-serverのインストール
すでにchefサーバがどこかにあるなら必要ありません。  
開発環境ではchef-serverは、opensource版の11系を利用しています。  
https://www.chef.io/download-open-source-chef-server-11/ からパッケージをダウンロードしてインストールします。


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