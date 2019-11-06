Welcome to the julia wiki!

MeCabを使う

現在(2019/10/28)時点の 公式MeCab.jl(v0.4)は julia1.0では動かない
1.0対応のフォークがこちらにある https://github.com/snthot/MeCab.jl

使い方は…
```
using MeCab
--> エラーが出る 「buildしろ」 と
---> buildすると Compatがないと言われる ---> Pkg.Add("Compat")しても 変わらない
原因がよくわからない…
Mecabの deps/build.jl の先頭付近の `using Compat`を外してみる
---> 通った。(結果falseが 出るが それで良いみたい)
```