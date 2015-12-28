# Vim Tips for Rubyist

僕はvimが好きだ。でもRubyは初心者だ。
これからきっと、meetalk開発でRubyでプログラムをたくさん書くことになると思う。
Rubyを書いている途中で出会うRubyを書く時に便利なvim tipsをここに書いていくこととする。


## Rubyのインデント

Rubyではタブ幅2を推奨しているとのこと。
以下のように設定すれば、tabは2spaceとなる。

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