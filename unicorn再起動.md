* unicorn の起動
```
rake unicorn:start
```
* unicorn の停止
```
rake unicorn:stop
```
* プロセス確認
```
ps -ef | grep unicorn | grep -v grep 
```