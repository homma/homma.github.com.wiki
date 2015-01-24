# About
- GDB の Tips をまとめます

# Manual
- https://sourceware.org/gdb/onlinedocs/gdb/

# Command Line Options
````
-q : 出力を抑制する
-batch : バッチモードで実行する。-ex と組み合わせて使用。
-ex "command" : command を実行する
-p <PID> : プロセス ID が <PID> のプロセスにアタッチする
````

# Tips

## 自動化

### ファイルにまとめたコマンドを実行する
- -p <PID> でプロセスにアタッチ
- batch -ex <command> でコマンドをバッチモードで実行
````
# gdb -q -p <PID> -batch -ex <command>
````

- ex.
````
# gdb -q python -p $(pgrep test01.py) -batch -ex "info functions"
````

## 変数
- https://sourceware.org/gdb/onlinedocs/gdb/Convenience-Vars.html

- $ で始まる変数名は自由に使って良い

## コマンド

### 文字列を出力する
````
printf "%s\n", <String Address>
````

## Python のスクリプトで操作する

### Python の起動
````
(gdb) python
>end
````