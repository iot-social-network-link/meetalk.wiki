##gitの利用ルール

* ブランチ名は、feature/***([client]or[server] + 機能名？)とする
* 新しいブランチを作成する場合、developに基づき作成すること。Featureからは作成しない
* ブランチを作成する単位は、１つの機能ごと。１つのブランチで複数機能の実装は行わない

##gitの利用手順

初回だけ、1を行う
他人が作成したブランチから開発する場合は、2-1
自分が新しくブランチ作成する場合は、2-2
ソースをサーバにあげるには、3と4
<pre>
■ 1.リモートリポジトリを取得する
$ git clone git@github.com:iot-social-network-link/meetalk.git
$ cd meetalk

■ 2-1.特定のブランチから最新のコードを読み込むとき
$ git checkout feature/client-***(機能名)
$ git pull origin feature/client-***(機能名)

■ 2-2. developからのブランチ作成
$ git checkout develop
$ git checkout -b feature/client-***(機能名)

■ 3. 特定のブランチへコードをpushするとき
$ git checkout -b feature/client-***(機能名)
$ git add **  (ファイル指定)
$ git commit -m '【コメント】'
$ git push origin feature/client-***(機能名)

■ 4.githubでプルリクエスト(featur -> developへのプル)
http://qiita.com/samurairunner/items/7442521bce2d6ac9330b
</pre>

## git-flowでの手順

<pre>
■ 事前準備
$ brew install git-flow

■ ブランチ作成
git flow feature start xxx
</pre>