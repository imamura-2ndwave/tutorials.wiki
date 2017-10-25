# タスク管理アプリを作成する

## Laravelとは

Laravelは、Webアプリケーションを効率的かつ高度に開発できるWebアプリケーションフレームワークです。
更にセキュリティにも気を配られており、安全とも言えます。また、Laravelを使ったWebアプリケーションは、PHPを使用して開発していきます。

## Vagrant共有フォルダ設定

```
  # 共有フォルダ設定
  config.vm.synced_folder "../tasklist", "/home/vagrant/tasklist", create: true, owner: 'apache', group: 'apache', mount_options: ['dmode=777', 'fmode=777']
```

Vagrantfileに上記を追記して、仮想マシンを再起動して設定を反映させてください。

```
$ vagrant ssh
$ ls -l ~/
```

`/home/vagrant` ディレクトリ、つまり `~/` がマウントされていることを確認する。

## Laravel5.5 サーバ要件

- PHP >= 7.0.0
- OpenSSL PHP拡張
- PDO PHP拡張
- Mbstring PHP拡張
- Tokenizer PHP拡張
- XML PHP拡張

上記の要件を満たしていること。

## Laravel5.5 インストール

ターミナルでComposerのcreate-projectコマンドを実行し、Laravelをインストールします。
インストール先は `~/` とします。

```
$ composer create-project --prefer-dist laravel/laravel ~/tasklist "5.5.*"
```

### Laravelバージョン確認

```
$ cd ~/tasklist
$ php artisan --version
Laravel Framework 5.5.18
```

## Git

### リポジトリの初期化

```
$ git init
```

### リポジトリのコミット

```
$ git add .
$ git commit -m "init Laravel Project"
```

## Laravelインストール設定

### Publicディレクトリ

Laravelをインストールできたら、Webサーバのドキュメント／Webルートがpublicディレクトリになるように設定してください。
このディレクトリのindex.phpは、アプリケーションへ送信された、全HTTPリクエストを始めに処理するフロントコントローラとして動作します。

```
$ sudo vim /etc/httpd/conf.d/microposts.conf

<VirtualHost *:80>
    DocumentRoot /data/microposts/public

    <Directory /data/microposts/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

```
$ sudo systemctl restart httpd
```

http://tutorial.example.com へアクセスし、次のようなLaravelの画面が表示されればok

![https://i.gyazo.com/feae0a52a32afb3b9f3e8507f28a354a.png](https://i.gyazo.com/feae0a52a32afb3b9f3e8507f28a354a.png)

### 設定ファイル

フレームワークで使用する設定ファイルは全てconfigディレクトリ下に設置しています。
それぞれのオプションにコメントがついていますので、使用可能なオプションを理解するため、ファイル全体に目を通しておくのが良いでしょう。

### ディレクトリパーミッション

Laravelをインストールした後に、多少のパーミッションの設定が必要です。
storage下とbootstrap/cacheディレクトリをWebサーバから書き込み可能にしてください。
設定しないとLaravelは正しく実行されません。チュートリアルでは共有ディレクトリの設定で全ディレクトリが777で書き込み可能になります。

### アプリケーションキー

次にインストール後に行うべきなのは、アプリケーションキーにランダムな文字列を設定することです。
ComposerかLaravelインストーラを使ってインストールしていれば、`php artisan key:generate`コマンドにより、既に設定されています。

通常、この文字列は３２文字にすべきです。キーは.env環境ファイルに設定されます。もし、.env.exampleファイルをまだ.envにリネームしていなければ、今すぐ行ってください。
アプリケーションキーが設定されていなければ、ユーザーセッションや他の暗号化済みデーターは安全ではありません！

### データベース設定

.env環境ファイルにMySQLデータベースへの接続情報を記載します。

```
DB_DATABASE=microposts
DB_USERNAME=vagrant
DB_PASSWORD=MySQL5.7
```

### その他の設定

Laravelのその他の設定は、最初に指定する必要がありません。すぐに開発を開始しても大丈夫です！
しかし、config/app.phpファイルと、その中の記述を確認しておきましょう。
アプリケーションに合わせ変更したい、timezoneやlocalのような多くのオプションが含まれています。

```
    'timezone' => 'Asia/Tokyo',
    'locale' => 'ja',
```

タイムゾーンと言語設定は最初に変更しておきましょう。

## Git

```
$ git status
$ git diff
$ git add .
$ git commit -m 'set timezone'
```

## データベースの作成

DB_DATABASE=microposts と環境変数を設定したので、 microposts データベースを作成します。

```
$ mysql -u vagrant -p
mysql> CREATE DATABASE microposts;
mysql> exit
```

## tinker起動

Laravel では php artisan tinker というコマンドを実行すると、Laravel の機能を REPL が起動します。
php -a と php artisan tinker との違いは、 Laravel ファイルが読み込まれるかどうかです。

```
$ php artisan tinker
```

下記のようなログが出て、 >>> というPHPコマンド待受状態になります。

```
Psy Shell v0.7.2 (PHP 5.5.9-1ubuntu4.20 — cli) by Justin Hileman
>>>
```

## tinker終了

exit; で tinker を終了することができます。

```
>>> exit;
```

## コードを変更したら tinker も再起動必須

Laravel プロジェクト上の PHP コードを変更すると tinker も再起動しないと変更後の PHP コードは反映されません。
注意してください。

## データベースとLaravelの接続設定

一度接続されているか確認するために tinker を起動(php artisan tinker)します。
tinker 上で、データベースの接続先を返す DB::connection(); を実行してみましょう。

```
>>> DB::connection();
```

ログとして `=> Illuminate\Database\MySqlConnection {#723}` のような表示が出てくればデータベースと接続できています。

`PDOException with message 'SQLSTATE[HY000] [2002] Connection refused'` とメッセージが返ってきた場合にはデータベースの接続ができていません。まずは、データベースの起動を確認し、起動しているのに接続されていなければ、再度先ほどの設定ファイルを見直してください。
