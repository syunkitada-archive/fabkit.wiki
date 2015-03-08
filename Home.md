# Fabkit

## はじめに
Fabkit(fabric kit)は、fabricをベースにしたデプロイ・マネージメント用のツールキットです。  
Fabkitの実態はfabfileで、fabricでのノード・スクリプト管理や、冪等性の保証したライブラリの提供をします。

## 開発動機
現在よく知られているデプロイツールとしてchefやansibleがあるが、基本的にファイルの配置やパッケージのインストールする分には良いが自由度が少ない。
一方で、fabricというツールがあるが、こちらはプログラムの制限が少なく自由にセットアップできるが、chefやansibleにあるノードやセットアップスクリプトの管理機能がない。fabkitは、fabricにこれらの機能を追加するために作成しています。

## Resources
1. [JP_Getting started](/fabrickit/fabkit/wiki/JP_GettingStarted)
2. [Tutorial1: Hello World](/fabrickit/fabkit/wiki/Tutorial1:-Hello-World)

## Tasks
* [node](/fabrickit/fabkit/tree/master/docs/node.md)
* [setup](/fabrickit/fabkit/tree/master/docs/setup.md)
* [check](/fabrickit/fabkit/tree/master/docs/check.md)
* [manage](/fabrickit/fabkit/tree/master/docs/manage.md)
* [databag](/fabrickit/fabkit/tree/master/docs/databag.md)
* [doc](/fabrickit/fabkit/tree/master/docs/doc.md)
* [test](/fabrickit/fabkit/tree/master/docs/test.md)
