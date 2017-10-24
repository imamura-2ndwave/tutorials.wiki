# Laravel

## Laravelとは

Laravelは、Webアプリケーションを効率的かつ高度に開発できるWebアプリケーションフレームワークです。
更にセキュリティにも気を配られており、安全とも言えます。また、Laravelを使ったWebアプリケーションは、PHPを使用して開発していきます。

# Laravel Microposts

## Vagrant共有フォルダ設定

```
  # 共有フォルダ設定
  config.vm.synced_folder "../microposts", "/data/microposts", create: true, owner: 'apache', group: 'apache', mount_options: ['dmode=777', 'fmode=777']
```

Vagrantfileに上記を追記して、仮想マシンを再起動して設定を反映させてください。

```
$ vagrant ssh
$ ls -l /data
```

`/data/microposts` ディレクトリがマウントされていることを確認する。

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
インストール先は `/data/microposts` とします。

```
$ composer create-project --prefer-dist laravel/laravel /data/microposts "5.5.*"
```

### Laravelバージョン確認

```
$ cd /data/microposts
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

## トップページの作成

共通で利用するレイアウトやエラーメッセージなども実装しておきましょう。
トップページは welcome.blade.php をそのまま修正していきましょう。

`routes/web.php`

```
Route::get('/', function () {
    return view('welcome');
});
```

最初から用意されているルーティングをそのまま利用したいと思います。

### View 共通レイアウト

`resources/views/layouts/app.blade.php`

```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Microposts</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    </head>
    <body>
        @include('components.header')
        <div class="container">
            @include('components.messages')
            @yield('content')
        </div>
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    </body>
</html>
```

### View メッセージ

`resources/views/components/messages.blade.php`

```
@if (count($errors) > 0)
    @foreach ($errors->all() as $error)
        <div class="alert alert-warning">{{ $error }}</div>
    @endforeach
@endif
```

### View ヘッダー（ナビバー）

`resources/views/components/header.blade.php`

```
<header>
    <nav class="navbar navbar-inverse navbar-static-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="/">Microposts</a>
            </div>
            <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
                <ul class="nav navbar-nav navbar-right">
                    <li><a href="#">Signup</a></li>
                    <li><a href="#">Login</a></li>
                </ul>
            </div>
        </div>
    </nav>
</header>
```

### View トップページ

`resources/views/welcome.blade.php`

```
@extends('layouts.app')

@section('content')
    <div class="center jumbotron">
        <div class="text-center">
            <h1>Welcome to the Microposts</h1>
        </div>
    </div>
@endsection
```

![https://i.gyazo.com/33c42faf177372b00613eb2c5388df69.png](https://i.gyazo.com/33c42faf177372b00613eb2c5388df69.png)

このような表示になっていればokです。

## Git

```
$ git status
$ git diff
$ git add .
$ git commit -m 'top page'
```

## ユーザ登録機能

次に、ユーザ登録機能を作成していきます。

### ユーザテーブルの設計

ユーザ登録機能なので、 User モデルを作成していきますが、まずはユーザデータを永続保存するために microposts データベースに users テーブルが必要です。

#### ユーザテーブル設計のマイグレーションファイル

実は Laravel がユーザテーブル設計のためのマイグレーションファイルを予め作成してくれています。中身を確認して作成される users テーブルを把握しておきましょう。

`database/migrations/2014_10_12_000000_create_users_table.php`

```
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('email')->unique();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    public function down()
    {
        Schema::drop('users');
    }
```

users テーブルには、 id, name, email, password などのカラムが作成されます。

### マイグレーションの実行

では、マイグレーションを実行して、 users テーブルを作成することにします。

```
$ php artisan migrate

Migration table created successfully.
Migrated: 2014_10_12_000000_create_users_table
Migrated: 2014_10_12_100000_create_password_resets_table
```

ユーザテーブル以外にもパスワードリセット用のマイグレーションファイルが予め作成されており、このときにパスワードリセット用のテーブルも作成されます。パスワードリセットについて詳しく知りたい方は[https://readouble.com/laravel/5.5/ja/authentication.html](認証 - Laravel 5.5)のパスワードリセットの項目をご覧ください。

マイグレーションで実際に作成されたテーブルをMySQLコマンドの `describe users;` で確認してみるのも良いでしょう。

## User モデルの確認

こちらも Laravel プロジェクトを作成した時点で用意されています。

`app/User.php`

```
class User extends Authenticatable
{
    use Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];
}
```

### $table

モデルと接続されるテーブル名は、モデル名によって決められます。例えば、 Message モデルは messages テーブルと自動的に接続されます。この規則を破って独自のモデル名を付けたい場合に、 $table を使用します。例えば、 Message モデルだけど、 msg テーブルを使いたいとなれば $table = 'msg' とすれば接続されます。

今回は User モデルに対して `users` テーブル名で、規則通りなので省略されています。

### $fillable

```
    protected $fillable = [
        'name', 'email', 'password',
    ];
```

後ほど、下記のように create() を使って一気にデータを代入し、そのままユーザを作成するというコードが登場します。
このように一気にデータを代入し保存するときには、その Model ファイルの中に $fillable を定義し、一気に代入可能なパラメータを配列として代入しておく必要があります。

```
User::create([
    'name' => $data['name'],
    'email' => $data['email'],
    'password' => bcrypt($data['password']),
]);
```

$fillableを定義しない場合は次のようにして保存するしかありません。

```
$user = new User;
$user->name = $request->name;
$user->email = $request->email;
$user->password = bcrypt($request->password);
$user->save();
```

$fillable は想定していないパラメータへのデータ代入を防ぎ、なおかつ、一気にデータを代入するために利用されます。セキュリティを意識したものです。

### bcrypt()

bcrypt() は暗号化する関数です。セキュリティの観点から、パスワードは暗号化してからデータベースに保存すべきで、パスワードを平文（そのまま）保存すべきではありません。まともなプロジェクトならパスワードは必ず暗号化します。

tinker を起動してどんな暗号化が行われるか確認しておきましょう。

```
>>> $password = bcrypt('secret')
=> "$2y$10$QS.UWlfBbMaw35/FjCJbtOtYCRjmD5UqbAEBrXRUan2cMB7StDtLO"
```

`$password = bcrypt('secret')` を何度も実行するとわかりますが、暗号化された暗号文も一定ではなく変化します。
しかし、下記のように、 Hash::check() を利用すると、どのような暗号文でもちゃんと元々`secret` だったことを判定することができます。

```
>>> Hash::check('secret', $password)
=> true

>>> Hash::check('secret1', $password)
=> false
```

ログイン認証時には内部で Hash::check() が呼び出されて暗号化されたパスワードと一致しているか確認しています。
ユーザ登録時のパスワードを、暗号化してからデータベースに保存することでき、更に、ログイン時にもパスワードの一致を確認することができます。

### $hidden

秘匿しておきたいカラムを指定しておくと、よしなに隠してくれます。例えば、 tinker で User::first() で取得したときに、 $hidden = ['password'] と代入されていると、 passoword は表示されません。ただし、 User::first()->password と明示すれば表示されます。

```
>>> use App\User;
>>> User::first()->password

>>> use App\User
>>> User::all()
=> Illuminate\Database\Eloquent\Collection {#735
     all: [],
   }

>>> $user = new User
>>> $user->name = 'test'
>>> $user->email = 'test@test.com'
>>> $user->password = bcrypt('test')
>>> $user->save()
>>> User::all()
=> Illuminate\Database\Eloquent\Collection {#723
     all: [
       App\User {#736
         id: 1,
         name: "test",
         email: "test@test.com",
         created_at: "2017-10-25 01:46:55",
         updated_at: "2017-10-25 01:46:55",
       },
     ],
   }
```

最後の all() の結果を見ると、 password が表示されていません。これは Model ファイル側のコードで $hidden として設定されているからです。
tinkerで以下もコードも試してみましょう。

```
>>> User::first()
=> App\User {#740
     id: 1,
     name: "test",
     email: "test@test.com",
     created_at: "2017-10-25 01:46:55",
     updated_at: "2017-10-25 01:46:55",
   }
>>> User::first()->password
=> "$2y$10$23XgNp6uYkRDPPucZ8sXCeetTcW8/U5j6wCVyKS21b41m/LZ3McSu"
```

## Router

ユーザを登録するための Controller も予め用意されています。 `app/Http/Controllers/Auth/RegisterController.php` です。
これについては次で解説します。

ここでは、ルーティングを下記のように設定してください。

`routes/web.php` ユーザ登録のルーティング追加

## ルート定義

```
$ php artisan make:auth
The [layouts/app.blade.php] view already exists. Do you want to replace it? (yes/no) [no]: [空Enter]
```

