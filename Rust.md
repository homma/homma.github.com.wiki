
## インストール
rustup を使用することが推奨されている  
[Rustのインストール](https://www.rust-lang.org/ja-JP/install.html)  
[rustup](https://github.com/rust-lang-nursery/rustup.rs/blob/master/README.md)

rustup をインストールすると、rustc や cargo もインストールされる

````sh
$ curl https://sh.rustup.rs -sSf | sh
$ echo 'export PATH="${HOME}/.cargo/bin:$PATH"' >> ~/.profile
$ rustc --version
````

rustup の削除は rustup self uninstall
````sh
 $ rustup self uninstall
````

rust 環境の更新は rust update
````sh
$ rust update
````

rustup の更新は rustup self update
````sh
$ rustup self update
````