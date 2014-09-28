# Chefのセットアップ
chef-serverは、事前に用意されてるものとします。

## chef-dkのインストール
chef-dkには、chefのコマンドツール（knifeや開発ツール）が含まれています。  
chefricでも、chefサーバを操作するためにknifeコマンドを利用しているので、これをインストールする必要があります。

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
