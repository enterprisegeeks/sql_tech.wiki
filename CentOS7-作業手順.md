## mysql

### インストール
rpmとか持ってきてビルド

## サービス
systemctl enable mysqld.service

## 接続
/var/log/mysql... にrootのパスワードが出ている。
mysql -uroot -pxxxxx

## パスワード変更

ログイン後、 set PASSWORD=PASSWORD("NEWPASSOWRD")
set PASSWORD=PASSWORD('P@ssw0rd')

## database 作成

show databases;
create database sample;
mysql -uroot -pXXXXX sample;

## 言語準備

## ruby の場合

yum のrubyが古いので、rbenvで実行する。

### rbenv 

```
sudo yum install git
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
```

### ruby-build

```
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
cd ~/.rbenv/plugins/ruby-build
sudo ./install.sh
sudo yum install -y openssl-devel readline-devel zlib-devel
rbenv install 2.4.0

rbenv rehash
rbenv global 2.4.0

gem update --system
gem install bundle
```

### mysql2

`bundle init` で Gemfile を作成し、 `gem "mysql2"` を追加。

musql-devel が必要になるので、インストール

```
sudo yum install mysql-devel
```

```
bundle install
```

## golang

```
sudo yum install epel-release
sudo yum install -y golang
```

mkdir ~/gocode

GOPATH の設定
```
echo export GOPATH=~/gocode >> ~/.bash_profile
echo export PATH=$PATH:$GOPATH/bin >> ~/.bash_profile
source~/.bash_profile
```

mysqlライブラリのインストール

```
go get github.com/go-sql-driver/mysql
```
