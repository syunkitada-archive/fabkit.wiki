# Chefric

## はじめに
Chefricは、chefとfabricを共存して利用するために開発しています。  
chefは、冪等性を保証したセットアップには向いていますが、制限が強く扱いづらい場面も多い。
そのため、大部分はchefでセットアップできても結局は手作業でのセットアップが発生してしまう場合が多い。  
一方でfabricは、冪等性の保証には向いてないが制限が少ないため、chefでできなかった部分をfabricにやらせることでchefとの共存をはかっている。

また、現在ではfabricに冪等性を保証できるような機能や、セットアップ対象のノードを管理する機能を加える事で、chefなしでもセットアップが可能になるような仕組みを提供している。(chefはオプションで利用可能）

## 目次
1. [Getting started](/syunkitada/chefric/wiki/JP_GettingStarted)
2. [Tutorial Node](/syunkitada/chefric/wiki/JP_Tutorial_Node)
3. [Tutorial Cook](/syunkitada/chefric/wiki/JP_Tutorial_Cook)
4. [Tutorial Chef](/syunkitada/chefric/wiki/JP_Tutorial_Chef)