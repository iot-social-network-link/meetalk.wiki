モデル設計

* User
```
    string   "name"
    integer  "room_id",    null: false
    datetime "created_at", null: false
    datetime "updated_at", null: false
    string   "gender"
```
* Room
```
    integer  "male"
    integer  "female"
    datetime "created_at", null: false
    datetime "updated_at", null: false
```