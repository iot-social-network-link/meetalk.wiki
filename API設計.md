# APIs for step1

## 今回作ったAPI

- 部屋に4人いるときだけTrueを返すAPI(http://localhost:3000/api/v1/room_full/$room_id)
- roomに入っている全ユーザ情報を返すAPI(http://localhost:3000/api/v1/users/$room_id)
- データベースに入っている全ユーザ情報を返すAPI(http://localhost:3000/api/v1/users)
- データベースに入っている全ルーム情報を返すAPI(http://localhost:3000/api/v1/rooms)

## JSONで取得したいとき

以下のように".json"を付け足してくださいな。

- http://localhost:3000/api/v1/full_room/1.json
- http://localhost:3000/api/v1/users.json


# APIs for step2

##Register window_id on User Table

- GetAPIで同室にいる他ユーザ情報取得するためのキー(wid)を保存する
- 登録処理は、それぞれのユーザが入室後に行う。理由：skywayで発行されるキー(windowid)をサーバに保存したいため
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Post
Argument: user_id, window_id
Return: True or False (result of registering the window_id)
```

##Get window_id with user_id

小島案)user_idから、ユーザ情報を取得する
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Get
Argument: user_id
Return: gender, name, window_id
```

松木案)widから、同室にいる他ユーザ情報取得する
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Get
Argument: window_id, roomid
Return: userid,gender,name
```

##Delete user_id
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Delete
Argument: window_id, roomid
Return: true / false
```

小島案)user_idでユーザ情報を消す。

(個人的にはクライアント側では常に一意にユーザきめれる識別子(自分のuser_id)を保持しておき、
それでAPIを操作するべきだと思っている。理由はAPIがシンプルになること、クライアント側で常に保持しておくデータは一つだけですみ(user_idだだけ保持しておけば、どのデータも取得、登録、削除できる)、実装がシンプルになると思う。)

```
URL: 後からここにAPIのパスかきます。
HTTP Method: Delete
Argument: user_id
Return: true / false (result of registering the window_id)
```


機能：
・指定されたuserを削除する
・指定されたroomの人数を減らす。例：男の削除リクエストされたら、男2人→男1人