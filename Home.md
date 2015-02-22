# Fabric

## 注意
現在、fabkitは度重なる仕様変更で、このドキュメントはほとんどあてになりません。
また、現在絶賛開発中のためベータ版すらありませんので、今の段階で使用する場合は注意してください。
3月末までにはドキュメント整備完了してベータ版としてリリースしたい！

## はじめに
Fabkitは、fabricをベースにしたデプロイ・マネージメントツールです。  
Fabkitの実態はfabfileで、fabricでのノード・スクリプト管理や、冪等性の保証したライブラリの提供を実現します。

## 開発動機
現在よく知られているデプロイツールとしてchefがある。しかしchefは、冪等性を保証したセットアップには向いているが、制限が強く扱いづらい場面も多い。そのためか、大部分はchefでセットアップできても結局は手作業でのセットアップやメンテが発生してしまう場合が多い。また、各ノードにクライアントパッケージをインストールする手間もあり導入が少し面倒である。

一方でfabricというツールがあるが、こちらはプログラムの制限は少なくshellスクリプトのようにセットアッププログラムを書くことができるが、制限がない分、冪等性の保証はプログラマーに任される。また、chefのようなノードの管理機能もない。

fabkitでは、これらの問題を解決するため、fabricベースでの、ノードやスクリプトの管理機能や、冪等性を保証するライブラリの提供を目指している。

## 目次
1. [Getting started](/syunkitada/chefric/wiki/JP_GettingStarted)
2. [Tutorial Node](/syunkitada/chefric/wiki/JP_Tutorial_Node)
3. [Tutorial Setup](/syunkitada/chefric/wiki/JP_Tutorial_Setup)
4. [Tutorial Chef](/syunkitada/chefric/wiki/JP_Tutorial_Chef)