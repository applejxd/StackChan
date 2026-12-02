# MyStackChan

[m5stack/StackChan](https://github.com/m5stack/StackChan) の fork。**ファームウェア（`firmware/`）だけ**を持ち、接続先のサーバーを自分で選べるようにする。

- 上流: `upstream` remote（`m5stack/StackChan`）。更新は `git fetch upstream && git merge upstream/main`。
- 削除したもの: `app/`・`remote/`・`server/`（上流の更新で戻ってくる場合は、削除側を採用する）。
- 上流のライセンスは MIT（`firmware/LICENSE`）。
- 自作の変更は `firmware/` の差分として小さく保ち、上流の README は `README.upstream.md` に残す。
