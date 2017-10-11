# Vagrantチュートリアル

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

### 初期 Vagrantfile

vagrant init コマンドにより下記の Vagrantfile が生成されます。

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
