---
name: palmimo-app
description: このリポジトリの Palmimo アプリ（Palmimo Portal から入れて動かすアプリ）を作る・直す・更新するときの手順。palmimo.toml・main.py・依存の追加・手元での実行・端末への反映（push とタグ）を扱う。
---

# Palmimo アプリの開発手順

このリポジトリは、Palmimo DevKit の管理画面 Palmimo Portal から入れて動かすアプリ。
人向けの説明（画面のスクリーンショット付き）は [README.md](../../../README.md)、
`palmimo.toml` の書き方の正本は [マニフェストの仕様](https://github.com/Jizai-inc/palmimo-devkit/blob/main/doc/reference/app-manifest.md)。
このスキルは、エージェントが手を動かす部分の順序と、黙って壊れやすい点だけを持つ。

## 1. Python プロジェクトにする（`pyproject.toml` が無いときだけ）

```bash
uv init --app --python 3.13
uv add palmimo-sdk
```

- `--python 3.13` は DevKit に入っている Python の版。ほかの版にすると、Portal が初回のインストールでその版を取りに行き、時間がかかる。
- 依存は `uv add <package>` で足す。`pip install` は使わない（Portal は `uv.lock` どおりに入れるので、lock に載らない依存は端末に入らない）。

## 2. `palmimo.toml` を書く

項目と規則は仕様を読んでから書く。ここでは間違えやすい点だけ:

- `name` は英小文字・数字・ハイフン（先頭は英字、40 文字まで）。端末上の ID は入れたときに決まり、後で `name` を変えても変わらない。apps.palmimo.dev に登録したあとは、サイトのアプリ名も変わらない。名前を決める前に、ユーザーに確かめる。
- `command` は配列で書く（シェルを通さない）。`{param}` は `[params.*]` の値に置き換わる。ただし `bool` の `{param}` は値にならない: 要素の全体を `{param}` だけにし、true なら `flag` に置き換わり、false なら要素ごと消える（`"--x={verbose}"` のように混ぜると検証で落ちる）。
- サーボ・顔の表示は `motor_display`、カメラは `camera`、マイク・スピーカーは `audio` を `devices` に宣言する。宣言しないデバイスはアプリから開けない。
- API キーなどの秘密は `[params.*]` ではなく `[env.*]` に宣言する。値はユーザーが Portal の「環境変数」画面で入れる。値をリポジトリに書かない。

## 3. `main.py` を書く

- `palmimo_sdk` の使い方は [palmimo-devkit のドキュメント](https://github.com/Jizai-inc/palmimo-devkit/tree/main/doc)を読む。
- `[params.*]` の値は `command` 経由でコマンドライン引数として届く。`[env.*]` の値は環境変数として届く。
- 端末上のアプリ ID は環境変数 `PALMIMO_APP_ID` に入る（Portal の外で動かすと無い）。
- 標準出力・標準エラーは Portal の「ログ」画面にそのまま出る。

## 4. 手元で確かめる

```bash
uv run python main.py <command の引数>
```

- サーボを動かすコードは、手元に実機が無ければ動かさない。実機で動かすのはユーザーが Portal から起動するとき。

## 5. 端末に反映する

push・タグはリポジトリの外に出る操作なので、実行する前にユーザーに確かめる。
どの入れ方か（GitHub から / zip で）分からなければ、先にユーザーに聞く。

1. `pyproject.toml`・`uv.lock`・`.python-version` も含めてコミットする。`.venv/` はコミットしない。
2. 入れ方で分かれる:
   - **GitHub から入れている**: push する。タグで入れている（または apps.palmimo.dev にタグで登録している）なら、新しいタグも作って push する。

     ```bash
     git push
     git tag v0.2.0
     git push origin v0.2.0
     ```

   - **zip で入れている**: push しても端末は変わらない。コミットしたファイルだけで zip を作る（`.venv/` を入れない）。`palmimo.toml` は zip の直下に置く。

     ```bash
     git archive -o my-app.zip HEAD
     ```

     `palmimo.toml` がサブディレクトリにあるときは、`git archive -o my-app.zip HEAD:<サブディレクトリ>` でそのディレクトリを直下にする。
3. 端末での操作（インストール・更新・タグの切り替え）はユーザーが Portal の画面で行う。README の該当する節を案内する:
   - 初めて入れる: README「2. DevKit へのインストール（アップロード）」
   - 更新する: README「4. アップデート」。zip で入れたアプリは更新できず、削除して入れ直す（パラメータなどの設定は消えるので控えてもらう）
4. apps.palmimo.dev に登録しているアプリなら、サイトの版も進める。端末の更新とは別の操作:
   - タグで公開している: push したタグ名をユーザーに伝え、サイトの自分のアプリの管理画面で「タグを追加」してもらう。
   - ブランチで公開している: push すれば GitHub からの通知でサイトが新しい版を記録する。反映されなければ、管理画面の「GitHub と同期」を押してもらう。

## 黙って壊れる点

- アプリのディレクトリにシンボリックリンクを置かない。Portal は、git から入れるアプリにシンボリックリンクが 1 つでもあると入れない。スキルを入れるツール（`npx skills add` など）が張るリンクも含む。
- `uv.lock` を更新したらコミットする。古い lock のままだと、手元で動いても端末では依存が足りない。
- `palmimo.toml` をリポジトリの直下から動かしたら、ユーザーに伝える。GitHub から入れるときは「サブディレクトリ」の指定が要り、zip は上のとおりそのディレクトリを直下にして作り直す。
