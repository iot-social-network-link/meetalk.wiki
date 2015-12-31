・入力したユーザid -> 自分のユーザid確認

`Object {id: 5, name: "hoge", gender: "male", room_id: 2, window_id: ""…}`

・他ユーザ名取得API

`api connect: url=/api/v1/user/4.jsonwith wid: ac0c44R_47470030752852701601830505420461`

`result: true  from:/api/v1/user/4.json`

・自ユーザ情報登録API

`api connect: url=/api/v1/window_id/ac0c44R_63536436786873807212346381364213.json?room_id=1`

`api response: url=/api/v1/window_id/ac0c44R_63536436786873807212346381364213.json?room_id=1`
`Object {result: false}`

・満室判定API

`api connect: url=/api/v1/room_full/1.json`

`result: true  from:/api/v1/room_full/1.json`

※debugフラグ導入して、本番ではログでないようにする必要あり