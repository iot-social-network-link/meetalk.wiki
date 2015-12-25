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

```
URL: 後からここにAPIのパスかきます。
HTTP Method: Post
Argument: user_id, window_id
Return: True or False (result of registering the window_id)
```

##Get window_id with user_id

```
URL: 後からここにAPIのパスかきます。
HTTP Method: Get
Argument: user_id
Return: window_id
```

松木案)widから、ユーザ情報取得する
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Get
Argument: window_id, roomid
Return: gender,name
```

##Delete user_id
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Delete
Argument: window_id, roomid
Return: true / false
```
機能：
・指定されたuserを削除する
・指定されたroomの人数を減らす。例：男の削除リクエストされたら、男2人→男1人