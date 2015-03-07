# Getting started

## 動作環境
* Python 2.6, 2.7 の実行環境
  * 開発は、Windowsで行っており、Centosでも簡単な実行テストを行っています。
  * 上記以外のOSでは実行テストはしていませんがFabricの動作する環境なら、おそらく利用できます。
  * Python3系でも動くかもしれない。

## セットアップ
``` bash
# セットアップファイル保存用のリポジトリを作成します
$ mkdir fabkit_repo
$ cd fabkit_repo

# fabkitをfabfileとしてダウンロードします
$ git clone https://github.com/syunkitada/fabkit.git fabfile

# 設定ファイルをexamplesからコピーしてくる
$ cp -r fabfile/examples/fabfile.ini fabfile/examples/.gitignore ./

# install requirements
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

    check    Run task function that begins with check of fabscript.
    databag  Set key-value to databag, or show value or list.
    doc      Dump docs, or show doc of task.
    manage   Run task function that match input pattern of fabscript.
    node     Load node and cluster from yaml files in node_dir.
    setup    Run task function that begins with setup of fabscript.
    test     Test tasks.
```
以上で、基本的なセットアップは完了です。

## WebAppのセットアップ（オプション）
fabkitでは、ローカルにサーバを立ててセットアップの実行結果をWeb上から閲覧することができます。  
WebAppが提供するのは閲覧機能だけで、ここからのセットアップは行えません。
``` bash
# WebAppは、Djangoを利用しています。まずは、DBを初期化します。
# また、superuserはWebからのログインに必要なので初期化時に作成してください。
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
Username (leave blank to use 'hoge'):
Email address:
Password:
Password (again):
Superuser created successfully.
Installing custom SQL ...
Installing indexes ...
Installed 0 object(s) from 0 fixture(s)
+ popd
~/fabkit_repo

# テストサーバの起動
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
```
以上で、WebAppのセットアップは完了です。