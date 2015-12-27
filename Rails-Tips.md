# Rails Tips

コマンド実行の際は、bundle execを冒頭につけるとプロジェクト内のシェルで起動する。

## デバッグ

### 開発サーバの起動

```
$ rails s
```

gem 'binding_of_caller'を入れているので、エラー画面でpryが使える。

### CLI起動

```
$ rails c
```

gem 'pry-rails'を入れているので、pryが起動する。

### ブレークポイント

コード内に`binding.pry`と書くと、そこで止まりpryが起動する。

### テスト用のデータを用意

```
$ rake db:seed
```

db/seeds.rbが実行される。

### ベストプラクティスのチェック

```
$ rails_best_practices -f html .
```

http://tnakamura.hatenablog.com/entry/2014/07/17/113000

## 環境整備

### 新しくpullしたときにしたほうがいいこと

* Gemfileが変更されている場合

```
$ bundle install --path /vendor/bundle
```

1回パスを指定すると、.bundle/configに`BUNDLE_PATH: vendor/bundle`
と書かれてるので、2回目以降は`$ bundle install`のみでも大丈夫

* DBが変更されている場合

```
$ rake db:drop
$ rake db:migrate
```

データベースを削除して再構築をする