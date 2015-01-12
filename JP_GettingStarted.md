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

``` bash
$ sudo yum install chef-server-11.1.6-1.el6.x86_64.rpm
$ sudo chef-server-ctl reconfigure
$ sudo chef-server-ctl status
run: bookshelf: (pid 8378) 380s; run: log: (pid 8377) 380s
run: chef-expander: (pid 8350) 386s; run: log: (pid 8349) 386s
run: chef-server-webui: (pid 8524) 358s; run: log: (pid 8523) 358s
run: chef-solr: (pid 8318) 388s; run: log: (pid 8317) 388s
run: erchef: (pid 8564) 345s; run: log: (pid 8413) 374s
run: nginx: (pid 8825) 77s; run: log: (pid 8547) 347s
run: postgresql: (pid 8161) 399s; run: log: (pid 8160) 399s
run: rabbitmq: (pid 7917) 415s; run: log: (pid 7916) 415s
```

### chef-dkのインストール
事前にchef-serverからユーザ登録をすませ、証明書を発行してもらいます。（秘密鍵の方をコピーしておく）

https://downloads.getchef.com/chef-dk/ からパッケージをダウンロードしてインストールします。
``` bash
$ sudo yum install chefdk-0.3.5-1.x86_64.rpm
```

続いて、knifeコマンドでChefサーバにアクセスするための設定ファイルを配置します。
``` bash
# 設定ファイルは、~/.chefにすべて入れます
# knifeコマンドはカレントディレクトリに.chefがある場合はそれを読み込み、そうでない場合は~/.chefを読み込みます
$ mkdir ~/.chef

# Chefサーバに格納されている証明書（chef-validator)をコピーしてくる
$ sudo cp /etc/chef-server/chef-validator.pem ~/.chef/
$ sudo chown owner:owner ~/.chef/chef-validator.pem

# 利用するアカウントの秘密鍵を[user].pemで保存する（WebUIのアカウント作成時に表示されたもの）
$ vim ~/.chef/`whoami`.pem

# ChefサーバのURL、アカウント名、認証に利用するファイルパスの情報をknife.rbに追記する
$ vim ~/.chef/knife.rb
# for chef-server
USER = ENV["USER"]
HOME = ENV["HOME"]
CHEFREPO_DIR = "~/chef-repo"

node_name        USER
chef_server_url  "https://[chef server hostname]"
client_key       "#{HOME}/.chef/#{USER}.pem"
validation_key   "#{HOME}/.chef/chef-validator.pem"
cookbook_path    ["#{CHEFREPO_DIR}/cookbooks"]


# knifeコマンドが使えたらOK
# knifeコマンドはカレントディレクトリの.chef/knife.rbを参照するので、chef-repo/で行います
$ knife user list
admin
hoge
```