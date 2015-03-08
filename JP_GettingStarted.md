# Getting started

## 動作環境
* Python 2.6, 2.7 の実行環境
  * 開発は、Windowsで行っており、Centosでも簡単な実行テストを行っています。
  * 上記以外のOSでは実行テストはしていませんがFabricの動作する環境なら、おそらく利用できます。
  * Python3系でも動くかもしれない。

## セットアップ
``` bash
# セットアップファイル保存用のリポジトリを作成します
$ mkdir fabkit-repo && cd fabkit-repo

# fabkitをfabfileとしてダウンロードします
$ git clone https://github.com/fabrickit/fabkit.git fabfile

# 設定ファイルをexamplesからコピーしてくる
$ cp -r fabfile/examples/fabfile.ini

# install requirements
$ sudo pip install -r fabfile/requirements.txt

$ ls
fabfile/  fabfile.ini

# 最初のfabコマンドを実行
# fabコマンド実行時に必要なディレクトリがない場合は、自動作成されます。
$ fab -l
"/home/owner/fabkit-repo/storage" is created.
"/home/owner/fabkit-repo/databag" is created.
"/home/owner/fabkit-repo/storage/log" is created.
"/home/owner/fabkit-repo/storage/tmp" is created.
"/home/owner/fabkit-repo/nodes" is created.
"/home/owner/fabkit-repo/fabscript" is created.
"/home/owner/fabkit-repo/fabscript/__init__.py is created."
"/home/owner/fabkit-repo/fablib" is created.
"/home/owner/fabkit-repo/fablib/__init__.py is created."
Available commands:

    check    Run task function that begins with check of fabscript.
    databag  Set key-value to databag, or show value or list.
    doc      Dump docs, or show doc of task.
    manage   Run task function that match input pattern of fabscript.
    node     Load node and cluster from yaml files in node_dir.
    setup    Run task function that begins with setup of fabscript.
    test     Test tasks.


# リポジトリはgitで管理することを推奨しています
$ cp fabfile/examples/.gitignore ./
$ git init
```
以上で、基本的なセットアップは完了です。


## WebAppのセットアップ（オプション）
fabkitでは、ローカルにサーバを立ててセットアップの実行結果をWeb上から閲覧することができます。  
WebAppが提供するのは閲覧機能だけで、ここからのセットアップは行えません。
``` bash
# WebAppは、Djangoを利用しています。まずは、DBを初期化します。
# また、superuserはWebからのログインに必要なので初期化時に作成してください。
$ cd fabfile/core/webapp/
$ ./manage.py syncdb
Creating tables ...
...

You just installed Django's auth system, which means you don't have any superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'hoge'):
Email address:
Password:
Password (again):
Superuser created successfully.
Installing custom SQL ...
Installing indexes ...
Installed 0 object(s) from 0 fixture(s)

# テストサーバの起動
$ ./fabfile/examples/runserver.sh `hostname`:8080

# 実際のサーバ運用ではDjangoのドキュメントにもあるとおりに、apacheなどで利用してください。
# 現在、中央サーバとなるものはないので、管理者が個々にローカルにサーバを立てて運用することを想定しています。

# Setup apache
$ sudo yum install httpd mod_wsgi -y

$ sudo mkdir -p /opt/fabkit/repo
$ sudo ln -s $HOME/fabkit-repo /opt/fabkit/repo/$USER
$ sudo chmod 701 $HOME
$ sudo chown -R apache:apache db.sqlite3

$ sudo cp fabfile/examples/httpd_vhost.conf /etc/httpd/conf.d/
$ sudo cp fabfile/examples/fabkit.wsgi /opt/fabkit/repo/owner/
$ sudo vim /etc/httpd/conf.d/
... change path, and etc..
$ sudo vim /opt/fabkit/repo/owner/fabkit.wsgi
... change path, and etc..
$ sudo service httpd restart
```
以上で、WebAppのセットアップは完了です。