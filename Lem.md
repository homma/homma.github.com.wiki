## Lem
- https://github.com/cxxxr/lem
> Lem is the editor/IDE well-tuned for Common Lisp.

## Install
````sh
$ brew install roswell
$ ros install cxxxr/lem
$ export PATH=${PATH}:${HOME}/.roswell/bin
$ lem
````

## Update
````sh
$ ros update cxxxr/lem
````

## Emacs Tips

## Keybind Tips

### キーバインドの探し方
- 実装を見るのが一番早い
- https://github.com/cxxxr/lem/blob/master/lib/core/command.lisp

### メタキー
- option キー
- Terminal.app の設定

### キーバインドヘルプ
- `ctrl-x ?` (`ctrl-x shift-/`)

### Lisp プログラムの評価
- プログラムの行末の一つ後ろに移動して `ctrl-e`
- `opt-:` (`opt-shift-;`) でミニバッファに移動して Lisp プログラムを入力する

### Window を分割する
- `ctrl-x 2`

### Window を消す
- `ctrl-x 0` でカーソルがあるウィンドウを消去
- `ctrl-x 1` でカーソルがあるウィンドウ以外を消去

### Window 間の移動
- `ctrl-o`

## Lem Tips

### 設定ファイル
- ~/.lem/init.lisp

### モードライン情報
`(lem:modeline-name lem::*current-window*)` でファイル名を取得できる

### vi-mode
- `opt-x vi-mode` で vi-mode を開始できる
- ~/.lem/init.lisp に `(lem-vi-mode:vi-mode)` を設定するとデフォルトで vi-mode になる
  - https://github.com/cxxxr/lem/tree/master/modes/vi-mode

- `j` や `k` を押しっぱなしにしてカーソルを移動すると、カーソルの表示がカーソルの移動に追随できないタイミングがある。  
  - vim と比較して、lem ではモードラインの更新が発生するため、画面の更新の遅れやチラツキが発生しているように感じる
- `opt-x vi-mode` で vi-mode を使用する場合と、`~/.lem/init.lisp` に `(lem-vi-mode:vi-mode)` を設定して vi-mode を使用する場合ではカーソルの移動速度が異なる

## ToDo

### Lem: モードラインが更新されないようにしたい
- モードラインの更新が入ると画面の更新が遅くなるため
- emacs だと `(setq mode-line-format nil)` でモードラインを消せる
- lem ではモードラインは `lem:modeline-format` みたいですが、`(setq lem:modeline-format nil)` しても表示は消えず