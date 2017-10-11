# Vagrantチュートリアル

## Vagrantダウンロード＆インストール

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

## Vagrant プラグインの導入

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

## Vagrant プラグインの更新

```
$ vagrant plugin update
```

最新版がインストールされていると思うが、念のため実行する。
プラグインも定期的に更新するようにする。
