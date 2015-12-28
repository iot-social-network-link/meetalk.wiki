##Rubyのインデント

Rubyではタブ幅2を推奨しているとのこと。
以下のように設定すれば、tabで2spaceとなる。

```
mkdir .vim/indent
touch .vim/indent/ruby.vim
```

ruby.vimには以下を記述

```
setlocal expandtab
setlocal tabstop=2 shiftwidth=2 softtabstop=2
setlocal autoindent
```
参考サイト：http://spangled-shalalala.hatenablog.com/entry/2014/06/10/224231