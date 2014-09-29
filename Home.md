# Chefric

## はじめに
Chefricは、chefとfabricを共存して利用するために開発しています。  
chefは、冪等性を保証したセットアップには向いていますが、制限が強く扱いづらい場面も多い。
そのため、大部分はchefでセットアップできても結局は手作業でのセットアップが発生してしまう場合が多い。  
一方でfabricは、冪等性の保証には向いてないが制限が少ないため、chefでできなかった部分をfabricにやらせることでchefとの共存をはかっている。

また、現在ではfabricに冪等性を保証できるような機能や、セットアップ対象のノードを管理する機能を加える事で、chefなしでもセットアップが可能になるような仕組みを提供している。(chefはオプションで利用可能）

## 動作環境
* CentOS (開発で利用しています、他のLinuxでも利用できるかもしれない）
* Fabric==1.10.0 (開発で利用しています、他のVersionでも利用できるかもしれない)
* chefdk-0.2.2-1 (オプション、Chefを利用する場合、他のVersionでも利用できるかもしれない）

## Getting started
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

### Option
* Chefを利用するにはChefをchefdkをインストールして、knifeコマンドを利用できる必要があります。  
  [Chefのセットアップ](/syunkitada/chefric/wiki/JP_SetupChef) を参照してください。