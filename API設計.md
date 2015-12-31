# 実装済のAPI

## Check whether there are four member or not
```
URL: http://localhost:3000/api/v1/room_full/$room_id
HTTP Method: Get
Argument: room_id
Return: True or False
```

## Get All user information in the room
```
URL: http://localhost:3000/api/v1/users/$room_id
HTTP Method: Get
Argument: room_id
Return: Users (all user information in the room)
```
##Register window_id on User Table

- GetAPIで同室にいる他ユーザ情報取得するためのキー(wid)を保存する
- 登録処理は、それぞれのユーザが入室後に行う。理由：skywayで発行されるキー(windowid)をサーバに保存したいため
```
URL: http://localhost:3000/api/v1/user/1
HTTP Method: Put
Argument: user_id, window_id
Return: True or False (result of registering the window_id)
```
以下でテストできます。
$ curl -X PUT http://localhost:3000/api/v1/user/1 -d "window_id=test2"



##Get User info with window_id and room_id

```
URL: http://localhost:3000/api/v1/window_id/$window_id?$room_id
HTTP Method: Get
Argument: window_id, room_id
Return: user_id,gender,name
```
以下のようにwindow_id(例はtest2がwindow_idです。)を指定してあげれば、ユーザ情報をとれます。
現在はroom_idを必須のパラメータにしているので、それを与えないとエラーはきます。
room_idがOptional(room_idを指定した場合だけ検索条件に追加)にしたい場合はいってください。
そのように変更します。

http://localhost:3000/api/v1/window_id/test2.json?room_id=4




## JSONで取得したいとき

以下のように".json"を付け足してくださいな。
```
- http://localhost:3000/api/v1/full_room/1.json
- http://localhost:3000/api/v1/users.json
```

#Todo
今後、実装予定のAPI

##Delete user_id
```
URL: 後からここにAPIのパスかきます。
HTTP Method: Delete
Argument: window_id, room_id
Return: true / false
```

