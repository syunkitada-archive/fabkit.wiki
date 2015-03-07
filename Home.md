# Fabkit

## はじめに
Fabkit(fabric kit)は、fabricをベースにしたデプロイ・マネージメント用のツールキットです。  
Fabkitの実態はfabfileで、fabricでのノード・スクリプト管理や、冪等性の保証したライブラリの提供をします。

## 開発動機
現在よく知られているデプロイツールとしてchefやansibleがあるが、基本的にファイルの配置やパッケージのインストールする分には良いが自由度が少ない。
一方で、fabricというツールがあるが、こちらはプログラムの制限は少なく自由なセットアップができが、冪等性の保証はプログラマーに任されるし、ノードやCookbookなどのセットアップスクリプトの管理機能が弱い。

fabkitは、fabricにノードやスクリプトの管理機能を追加し、冪等性を保証するライブラリを提供する。

## Resources
1. [Getting started](/fabrickit/fabkit/tree/master/docs/JP_GettingStarted)
2. [JP_Tutorial](/fabrickit/fabkit/wiki/JP_Tutorial)

## Tasks
* [node](/fabrickit/fabkit/tree/master/docs/node.md)
* [setup](/fabrickit/fabkit/tree/master/docs/setup.md)
* [check](/fabrickit/fabkit/tree/master/docs/check.md)
* [manage](/fabrickit/fabkit/tree/master/docs/manage.md)
* [databag](/fabrickit/fabkit/tree/master/docs/databag.md)
* [doc](/fabrickit/fabkit/tree/master/docs/doc.md)
* [test](/fabrickit/fabkit/tree/master/docs/test.md)
