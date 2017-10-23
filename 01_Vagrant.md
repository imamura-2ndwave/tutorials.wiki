# Vagrantチュートリアル

**チュートリアルのため、意図的にセキュリティ設定や詳細設定は省略しています。※本番環境構築の際は参考にしないでください。**

## Vagrantの導入経緯

今までは各自がローカルにXAMPPやMAMPで環境構築して開発をしていました。複数のプロジェクトを管理するようになってくるとPHPやMySQLのバージョンが異なってきたり、プロジェクトごとにphp.iniやmy.cnfの設定が異なる場合もあり管理が煩雑になっていました。またローカルとステージングでOSが異なることによる問題も発生していました。

### Vagrantの導入メリット

- 本番環境に近い環境で開発をすることができる
- 環境構築を一度してしまえばbox化して全員と共有することが可能
  - 社外の人等にもboxファイルを渡せばまったく同じ環境を開発できる
- 公開ネットワーク設定することで社内へ公開することができる
- 複数のプロジェクトを構築する際も別々の環境を構築することができる

### インフラツールについて

| 種類                                | ツール名            | 概要                             |
|:-----------------------------------|:------------------|:--------------------------------|
| Orchestration - アプリケーションデプロイ | Capistrano        | Ruby 製の自動デプロイツール           |
| Orchestration - アプリケーションデプロイ | Deployer          | PHP 製の自動デプロイツール            |
| Configuration - ミドルウェアレベルの設定 | Chef              | Ruby 製のサーバ設定や更新自動化ツール   |
| Configuration - ミドルウェアレベルの設定 | Puppet            | Ruby 製のサーバ設定や更新自動化ツール   |
| Configuration - ミドルウェアレベルの設定 | Ansible           | Python 製のサーバ設定や更新自動化ツール |
| Bootstrapping - ＯSのインストール設定   | Vagrant           | Ruby 製の仮想開発環境構築ツール        |
| Bootstrapping - ＯSのインストール設定   | Docker            | コンテナ型のアプリケーション実行環境     |
| Bootstrapping - ＯSのインストール設定   | Packer            | マシン・イメージの自動生成や管理ツール    |
| VitualTechnology - 仮想化技術        | VirtualBox        | 仮想マシン                         |
| VitualTechnology - 仮想化技術        | VMWare            | 仮想マシン                         |
| VitualTechnology - 仮想化技術        | Hyper-V           | 仮想マシン                         |
| VitualTechnology - 仮想化技術        | Parallels Desktop | 仮想マシン                         |

他にもたくさんありますが、今回のチュートリアルでは Vagrant, VirtualBoxを使用します。

## インフラツールの導入

### Vagrantダウンロード＆インストール

- Virtual Box https://www.virtualbox.org/wiki/Downloads
- Vagrant https://www.vagrantup.com/downloads.html
- 各種最新版をインストールする。定期的にアップデートを行う。

```
$ vagrant -v
Vagrant 2.0.0
$ VBoxManage -v
5.1.28r117968
```

バージョンを確認する。
上記と異なっていても問題ありません。

### Vagrant プラグインの導入

```
$ vagrant plugin list
vagrant-hostsupdater (1.0.2)
  - Version Constraint: > 0
vagrant-share (1.1.9, system)
  - Version Constraint: > 0
vagrant-vbguest (0.15.0)
  - Version Constraint: > 0

* 足りないものはインストール
$ vagrant plugin install vagrant-hostsupdater
$ vagrant plugin install vagrant-share
$ vagrant plugin install vagrant-vbguest
```

### Vagrant プラグインの更新

```
$ vagrant plugin update
```

最新版がインストールされていると思うが、念のため実行する。
プラグインも定期的に更新するようにする。

### hosts ファイルに書き込み権限を付与

```
$ sudo chmod 777 /etc/hosts
```

`vagrant-hostsupdater` プラグインにより、起動及び終了時に `/etc/hosts` ファイルを更新します。
この時権限がないとログインパスワードの入力を求められるため書き込み権限を付与しておきます。

## チュートリアル開始

```
$ mkdir -p ~/projects/tutorials/tutorial-vagrant
$ cd ~/projects/tutorials/tutorial-vagrant
$ vagrant init centos/7
$ vagrant up
```

- https://app.vagrantup.com/boxes/search
  - `vagrant init` するときのboxはここから探します。
  - https://app.vagrantup.com/centos/boxes/7 今回はこのboxを使用しています。

### 初期 Vagrantfile

vagrant init コマンドにより下記の Vagrantfile が生成されます。
Vagrantfile ファイルはrubyで記述されています。

```
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "centos/7"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  # config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  # config.vm.network "forwarded_port", guest: 80, host: 8080

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine and only allow access
  # via 127.0.0.1 to disable public access
  # config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  # config.vm.network "private_network", ip: "192.168.33.10"

  # Create a public network, which generally matched to bridged network.
  # Bridged networks make the machine appear as another physical device on
  # your network.
  # config.vm.network "public_network"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"

  # Provider-specific configuration so you can fine-tune various
  # backing providers for Vagrant. These expose provider-specific options.
  # Example for VirtualBox:
  #
  # config.vm.provider "virtualbox" do |vb|
  #   # Display the VirtualBox GUI when booting the machine
  #   vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
  #   vb.memory = "1024"
  # end
  #
  # View the documentation for the provider you are using for more
  # information on available options.

  # Enable provisioning with a shell script. Additional provisioners such as
  # Puppet, Chef, Ansible, Salt, and Docker are also available. Please see the
  # documentation for more information about their specific syntax and use.
  # config.vm.provision "shell", inline: <<-SHELL
  #   apt-get update
  #   apt-get install -y apache2
  # SHELL
end
```

ほとんどコメントアウトされています。実際に有効なのは下記の3行のみです。
チュートリアルではややこしくなるのでコメントは削除して進めます。

```
Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"
end
```

```
* 仮想環境へログイン
$ vagrant ssh
* rootユーザーへ昇格
$ sudo su -
```

コードタグ内のマークの意味は下記の通りです。

- `$` マークは 一般(vagrant) ユーザー
- `#` マークは rootユーザー
- `>` マークは MySQLターミナル
- `*` マークは コメント、補足事項

### SSH接続情報の確認

```
$ vagrant ssh-config
Host default
  HostName 127.0.0.1
  User vagrant
  Port 2222
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  IdentityFile /Users/yuki/projects/tutorials/tutorial-vagrant/.vagrant/machines/default/virtualbox/private_key
  IdentitiesOnly yes
  LogLevel FATAL
```

`ssh vagrant@127.0.0.1 -p 2222 -i /Users/yuki/projects/tutorials/tutorial-vagrant/.vagrant/machines/default/virtualbox/private_key` のSSHコマンドで接続できます。

### SSH接続情報を登録

```
$ vagrant ssh-config --host=tutorial-vagrant >> ~/.ssh/config
```

`ssh tutorial-vagrant` 任意の名称でSSH接続できます。
ただし、複数の仮想環境を同時に起動した場合はポート番号が変わったりするので注意してください。

SSHに関しては以上です。引き続きvagrant内で環境設定を進めます。仮想環境へSSH接続し、rootユーザーに昇格してください。

### yumのミラーサイト設定

パッケージの更新の際に海外のミラーサイトを選択されてしまうとパッケージのダウンロードだけでかなりの時間がかかってしまいます。
日本のミラーサイトを指定することでダウンロード時間を短縮します。

- `/etc/yum/pluginconf.d/fastestmirror.conf` をバックアップ
- `/etc/yum/pluginconf.d/fastestmirror.conf` へinclude_only, preferの2行追記します。

```
# cp /etc/yum/pluginconf.d/fastestmirror.conf /etc/yum/pluginconf.d/fastestmirror.conf.org
# cat << EOS | sudo tee -a /etc/yum/pluginconf.d/fastestmirror.conf
include_only=.jp
prefer=ftp.iij.ad.jp
EOS
```

`cat << EOS ... EOS` はヒアドキュメントです。

### yumのミラーサイト設定確認

```
# yum repolist
```

### yumのアップデート

OSをアップデートします。

```
# yum -y update
```

### yumの自動アップデート

```
# yum -y install yum-cron
```

- 設定ファイルのバックアップ
- apply_updates=yes指定で自動アップロートの有効化

```
# cp /etc/yum/yum-cron.conf /etc/yum/yum-cron.conf.org
# grep "apply_updates" /etc/yum/yum-cron.conf

# sed -i 's/apply_updates = no/apply_updates = yes/' /etc/yum/yum-cron.conf
# diff /etc/yum/yum-cron.conf /etc/yum/yum-cron.conf.org
```

- yum-cronの起動、有効化

```
# systemctl start yum-cron
# systemctl enable yum-cron
```

### 開発ツールの導入

インストールしておいて損はないです。日本語サポートだったり、zip, unzip, wget コマンドなどその他便利コマンドがインストールされます。

```
# yum -y groupinstall "Base" "Development tools" "Japanese Support"
```

### 日本語化

```
# localectl

# timedatectl set-timezone Asia/Tokyo
   System Locale: LANG=en_US.UTF-8
       VC Keymap: us
      X11 Layout: n/a

# localectl set-locale LANG=ja_JP.utf8
# localectl set-keymap jp106
# yum -y install man-pages-ja

* 確認
# date
Thu Oct 12 00:56:39 JST 2017

# localectl
   System Locale: LANG=ja_JP.utf8
       VC Keymap: jp106
      X11 Layout: jp
       X11 Model: jp106
     X11 Options: terminate:ctrl_alt_bksp
```

### SELinuxの無効化

- setenforce でSELinuxの設定を一時的に変更できます。(再起動すると元に戻る)
- `/etc/selinux/config` を書き換えて恒久的に無効にします。

```
# setenforce 0
# sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config

# getenforce
Permissive
```

`vagrant reload` した後に再度コマンドを実行します。

```
# getenforce
Disabled
```

### chrony(NTP)のインストール

- chrony インストール、起動、有効化
- CentOS7では標準インストールされています。念のため入れます。

```
# yum -y install chrony
# systemctl start chronyd
# systemctl enable chronyd
```

- chrony の時刻同期状態を確認する

```
# chronyc sources
210 Number of sources = 4
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^? y.ns.gin.ntt.net              2   6     1    17  +3410us[+3410us] +/-  101ms
^* chobi.paina.net               2   6    37    89  -4845ns[ +305us] +/-   27ms
^- time.platformnine.com         3   6    77    25   -726us[ -726us] +/-   70ms
^- 34nm.com                      2   6    77    23   -144us[ -144us] +/-  180ms
```

- M ソースのモードを示します。
  - `^` はサーバーを接続している参照クロック
  - `=` はピアを接続している参照クロック
  - `#` はローカル接続している参照クロック
- S ソースの状態を示します。
  - `*` はchronyd が現在同期しているソースを示します。
  - `+` は選択されたソースと結合される受け入れ可能なソースを示します。
  - `-` は受け入れ可能なソースで結合アルゴリズムに除外されたものを示します。
  - `?` は接続が切断されたソース、またはパケットがすべてのテストをパスしないソースを示します。
  - `x` はchronyd が falsetickerと考える(その時間が他の大半のソースと一致しない)クロックを示します。
  - `~` は時間の変動性が大きすぎるように見えるソースを示します。
  - `?` は条件が少なくとも3つのサンプルが収集されるまで開始時に表示されます。
- Name/IP address
  - ソースの名前またはIPアドレス、または参照クロックの参照IDを表示します。
- Stratum
  - ソースの階層を示します。
- Poll
  - ソースがポーリングされる間隔。底が2の対数を表わしたもの。値が6であれば2の6乗。
- Reach
  - 最近の8回の通信で有効な返信が受信されたかどうかを示す。値が377で最近8回の通信が全て成功。
- LastRX
  - ソースから最後の受信したのがいつだったかを示す。通常は秒単位。10y（10年）は、まだ、受信できていない。
- Last sample
  - ローカルクロックと最後に測定されたソースのオフセットを表示する。

### Apache2.4をインストール

```
# yum -y install httpd
# httpd -v
Server version: Apache/2.4.6 (CentOS)
Server built:   Aug 23 2017 15:47:21
```

- Apache2.4の起動、有効化、ステータス確認

```
# systemctl start httpd
# systemctl enable httpd
# systemctl status httpd
```

### Vagrantfileの更新、反映

```
$ vim Vagrantfile
Vagrant.configure("2") do |config|
  # Boxの設定
  config.vm.box = "centos/7"
  # ホスト名の設定
  config.vm.hostname = "swave.example.com"
  # ネットワーク設定
  config.vm.network :private_network, ip: "192.168.33.10"
end
```

Vagrantfile の変更を反映させるため、vagrantを再起動する。

```
$ vagrant reload
```

- http://192.168.33.10
- http://swave.example.com
- [テストページ](https://i.gyazo.com/67414ce9992bbfe176100a8c88ee692b.png) が表示されればok

### DocumentRootにHTMLファイルを作成して表示

```
# cat /etc/httpd/conf/httpd.conf | grep DocumentRoot
DocumentRoot "/var/www/html"
```

```
# echo "Hello World" > /var/www/html/index.html
# cat /var/www/html/index.html
```

- http://swave.example.com
- 反映されたか確認する。

```
# rm -f /var/www/html/index.html
```

- 確認できたら削除

### 最新版のGitをインストールする

- CentOS7の標準のGitはバージョンが古すぎるのでアンインストール

```
# git --version
git version 1.8.3.1

# yum -y remove git
```

- Gitのインストールに必要なパッケージのインストール

```
# yum -y install curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
```

- https://www.kernel.org/pub/software/scm/git 最新バージョンを確認する

```
# GITVERSION="2.14.2" &&
wget https://www.kernel.org/pub/software/scm/git/git-$GITVERSION.tar.gz &&
tar -zxf git-$GITVERSION.tar.gz &&
cd git-$GITVERSION &&
make prefix=/usr/local all &&
make prefix=/usr/local install &&
cd ../ &&
rm -rf git-$GITVERSION* &&
unset GITVERSION &&
exec bash &&
git --version
```

### Gitの設定

一般(vagrant)ユーザーで行う。

```
* git の出力に色を付ける
$ git config --global color.ui true

* git パーミッションの変更を無視
$ git config --global core.filemode false

* git ファイル名の大文字・小文字の変更を検知
$ git config --global core.ignorecase false

* ユーザー名を適宜設定(GitHubのユーザー名と一致している必要はない)
$ git config --global user.name "2ndwave.imamura"

* メールアドレスを適宜設定
$ git config --global user.email "imamura@2ndwave.jp"

* git 設定の確認
$ git config -l
```

### PHP7.1のインストール

```
# yum -y install http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
# yum -y install --enablerepo=remi-php71 php
# php -v
PHP 7.1.10 (cli) (built: Sep 27 2017 08:27:18) ( NTS )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
```

### PHP拡張ライブラリのインストール(Laravel)

https://readouble.com/laravel/5.4/ja/installation.html

Laravelを使用するにあたって以下の要件を満たす必要がある。

PHP >= 5.6.4	PDO PHP拡張	Tokenizer PHP拡張
OpenSSL PHP拡張	Mbstring PHP拡張	XML PHP拡張

```
# yum -y install --enablerepo=remi-php71 php-pdo php-tokenizer php-openssl php-mbstring php-xml
```

- PHPからMySQLを操作するのでライブラリを導入

```
# yum -y install --enablerepo=remi-php71 php-mysqlnd
```

- 拡張ライブラリの導入確認

```
# php -m
```

### php.ini の設定

```
# cp /etc/php.ini /etc/php.ini.org
```

- 変更点のみ

```
# vim /etc/php.ini

; エラーログ関連
error_reporting = E_ALL | E_STRICT
display_errors = On
log_errors = On
error_log = /var/log/php_error.log

; 文字コード関連
default_charset = "UTF-8"
mbstring.language = Japanese
mbstring.http_input = pass
mbstring.http_output = pass
mbstring.encoding_translation = Off
mbstring.detect_order = auto

; メモリ管理
memory_limit = 128M
post_max_size = 20M
upload_max_filesize = 20M

; セキュリティ関連
expose_php = Off

; 日付関連
date.timezone = "Asia/Tokyo"

; その他
short_open_tag = Off
register_argc_argv = On
max_execution_time = 60
```

- Apacheに反映させるため、再起動

```
# systemctl restart httpd
```

- PHPが動作するか確認

```
# echo "<?php phpinfo();" > /var/www/html/index.php
# cat /var/www/html/index.php
```

- http://swave.example.com

```
# rm -f /var/www/html/index.php
```

### Composer のインストール

http://2ndtrac.com/trac/swave/wiki/comopser

```
# yum -y install --enablerepo=remi-php71 composer
```

### Composer 高速化

Composerは一般(vagrant)ユーザーで実行する。

```
$ composer -V
Composer version 1.4.2 2017-05-17 08:17:52

$ composer config -g repos.packagist composer https://packagist.jp
$ composer global require hirak/prestissimo
$ composer clear-cache
```

### MySQL5.7 のインストール

- MariaDBのアンインストール
  - MariaDBが入っているとMySQLと競合してエラーを起こすらしいので削除しておく。

```
# yum -y remove mariadb-libs
```

- 最新のMySQL Yum Repositoryはここを参照: https://dev.mysql.com/downloads/repo/yum

```
# yum -y install https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
# yum -y install mysql-community-server
# mysql -V
mysql  Ver 14.14 Distrib 5.7.19, for Linux (x86_64) using  EditLine wrapper
```

- 設定ファイルバックアップ
- ログディレクトリ作成

```
# cp /etc/my.cnf /etc/my.cnf.org
# mkdir -p /var/log/mysql
# chown -R mysql:mysql /var/log/mysql
```

```
# vi /etc/my.cnf

# http://dev.mysql.com/doc/refman/5.7/ja/server-configuration-defaults.html

[mysqld]
#====================
# Global Buffer
key_buffer_size = 32M
innodb_buffer_pool_size = 256M
innodb_log_buffer_size = 8M

#====================
# Thread Buffer
sort_buffer_size = 2M
myisam_sort_buffer_size = 64K
read_buffer_size = 1M
join_buffer_size = 128M
read_rnd_buffer_size = 2M

#====================
# Log
log_timestamps = SYSTEM

# Binary Log
server-id = 01
log-bin = /var/log/mysql/mysql-bin.log
binlog-ignore-db = mysql
binlog-format = ROW
expire_logs_days = 7

# Error Log
log-error = /var/log/mysql/mysql-error.log
log-warnings = 1

# Slow Query Log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mysql-slow.log
long_query_time = 5.0
log_queries_not_using_indexes = 0

# General Log
general_log = 1
general_log_file = /var/log/mysql/mysql-query.log

#====================
## System Data
datadir = /var/lib/mysql
socket = /var/lib/mysql/mysql.sock
pid-file = /var/run/mysqld/mysqld.pid

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links = 0

#====================
### Encode
character_set_server = utf8mb4
collation_server = utf8mb4_unicode_ci

[client]
default-character-set = utf8mb4

[mysqldump]
default-character-set = utf8mb4
```

- MySQLの起動、有効化、ステータス確認

```
# systemctl start mysqld
# systemctl enable mysqld
```

- MySQL初期パスワード取得

```
# cat /var/log/mysql/mysql-error.log | grep 'temporary password' | awk -F ': ' '{print $NF}'
rrssYir.5cpK
```

MySQLの最低限のセキュリティ設定を行ってくれる `mysql_secure_installation` コマンドを実施します。
MySQLのrootユーザーの新しいパスワードは: `MySQL5.7` とします。

```
# mysql_secure_installation
```

このコマンドはMySQLの最低限のセキュリティ設定を行ってくれます。
※MySQL5.6と違って、空EnterするとSkipされるので注意。
内容は次のとおりです。

- root ユーザーのパスワードの変更
  - `Enter password for user root: 初期パスワードを入力する`
  - `New password: 新しいパスワードを入力する`
    - 8文字以上、数値、英字小、英字大、記号を含むパスワードにする。（MEDIUM）
  - `Re-enter new password: 再度同じ新しいパスワードを入力する`
- ポリシーに沿った root ユーザーパスワードの設定 (VALIDATE PASSWORD プラグインをインストールした場合)
  - `Change the password for root ? ((Press y|Y for Yes, any other key for No) : n`
  - 既にrootユーザーのパスワードは変更したので`n`を入力。
  - yesにしてしまった場合は、再度rootユーザーのパスワードを設定し直す。
- anonymous ユーザーの削除
  - `Remove anonymous users? (Press y|Y for Yes, any other key for No) : y`
  - 匿名ユーザーを削除します。
- リモートホストから root ユーザーでログインするのを禁止する
  - `Disallow root login remotely? (Press y|Y for Yes, any other key for No) : y`
- testデータベースの削除 (存在する場合)
  - `Remove test database and access to it? (Press y|Y for Yes, any other key for No) : y`
- 権限テーブルの読込
  - `Reload privilege tables now? (Press y|Y for Yes, any other key for No) : y`

### MySQLログイン＆文字コード確認

```
# mysql -u root -p
> show variables like "%character%";
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8mb4                    |
| character_set_connection | utf8mb4                    |
| character_set_database   | utf8mb4                    |
| character_set_filesystem | binary                     |
| character_set_results    | utf8mb4                    |
| character_set_server     | utf8mb4                    |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec)
```

### MySQLユーザーの作成＆権限反映

```
> GRANT ALL PRIVILEGES ON *.* TO vagrant@localhost IDENTIFIED BY 'MySQL5.7';
> FLUSH PRIVILEGES;
> SELECT Host, User FROM mysql.user;
```

- `vagrant@localhost` ユーザーが追加されて入ればok

### .mylogin.cnf

#### 一般(vagrant)ユーザーで実施

```
$ mysql_config_editor set --user=vagrant --password
$ mysql_config_editor set --user=vagrant --password --login-path=mysqldump
$ mysql_config_editor print --all
[client]
user = vagrant
password = *****
[mysqldump]
user = vagrant
password = *****
```

```
$ mysql
```

- ログインできることを確認

#### rootユーザーで実施

```
# mysql_config_editor set --user=root --password
# mysql_config_editor set --user=root --password --login-path=mysqldump
# mysql_config_editor print --all
[client]
user = root
password = *****
[mysqldump]
user = root
password = *****
```

```
$ mysql
```

- ログインできることを確認

### ログローテート

```
# vi /etc/logrotate.d/httpd

/var/log/httpd/*log {
    daily
    rotate 60
    dateext
    compress
    delaycompress
    notifempty
    missingok
    sharedscripts

    postrotate
        /sbin/service httpd reload > /dev/null 2>/dev/null || true
    endscript
}
```

```
# chmod 644 /etc/logrotate.d/httpd
# logrotate -dv /etc/logrotate.d/httpd
# ls -lrt /var/log/httpd
```

```
# vi /etc/logrotate.d/mysql

/var/log/mysql/mysql-error.log
/var/log/mysql/mysql-query.log
/var/log/mysql/mysql-slow.log {
    daily
    rotate 30
    dateext
    compress
    delaycompress
    notifempty
    missingok
    sharedscripts

    postrotate
        # just if mysqld is really running
        if test -x /usr/bin/mysqladmin && /usr/bin/mysqladmin ping &>/dev/null
        then
            /usr/bin/mysqladmin flush-logs
        fi
    endscript
}
```

```
# chmod 644 /etc/logrotate.d/mysql
# logrotate -dv /etc/logrotate.d/mysql
# ls -lrt /var/log/mysql
```

### Nodejs, yarnのインストール

- https://nodejs.org/ja/download/package-manager

```
# wget https://dl.yarnpkg.com/rpm/yarn.repo -O /etc/yum.repos.d/yarn.repo
# curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -

# yum -y install nodejs
# node -v
v6.11.4

# yum -y install yarn
# yarn --version
1.2.0
```

### 便利ツールのインストール

```
# yum -y install epel-release
# yum -y install tree pv dstat
```

### bash 設定

**一般(vagrant)ユーザーで実施**

- `~/.bash_aliases` 作成

```
$ cat << EOS | tee -a ~/.bash_aliases
alias ll='ls -lh --time-style=long-iso'
alias la='ls -alh --time-style=long-iso'
alias art='php artisan'
alias serve='php artisan serve --host 0.0.0.0'
alias fresh='php artisan migrate:fresh --seed'
alias tinker='php artisan tinker'
alias test='vendor/bin/phpunit --colors=always'
alias dep='vendor/bin/dep'
EOS
```

- `~/.bash_github` 作成

```
$ cat << EOS | tee -a ~/.bash_github
if [ -f ~/.ssh/keys/github ]; then
    eval `ssh-agent` 1>/dev/null 2>/dev/null
    ssh-add ~/.ssh/keys/github 1>/dev/null 2>/dev/null
fi
EOS
```

- `~/.bashrc` 作成

```
$ cat << EOS | tee -a ~/.bashrc
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi

if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

if [ -f ~/.bash_github ]; then
    . ~/.bash_github
fi
EOS
```

- bash設定の反映

```
$ source ~/.bashrc
```