---
title: "gui-chat-protocol は MulmoKit になった。README と仕様から読む Mulmo App の作り方"
emoji: "🧩"
type: "tech"
topics: ["AI", "ClaudeCode", "typescript", "vue", "個人開発"]
published: true
publication_name: "singularity"
---

経費の入力を楽にしたくて、表計算ソフトにマクロを書いたことがあります。そのうちチームでも使いたくなって、チャットツールのボットに作り直しました。AI のチャットが便利になってからは、そこでも同じことをさせたくなって、また一から作り直します。

中身はほとんど変わっていないのに、載せる場所が変わるたびに書き直しになる。入力欄の並びも、確認の画面も、データの置き場所も、その場所の流儀に合わせて作り直すことになります。

そんな経験はないでしょうか。

この記事では、その書き直しを減らすための部品の規格として作られてきた gui-chat-protocol が、MulmoKit という道具一式の一部になり、それで作るアプリが Mulmo App と呼ばれるようになった経緯と、いま何ができるのかを紹介します。

## この記事で読む資料

書いてある内容は、次の公開資料から確かめたものだけです。推測は書きません。意見は最後の節に分けて書きます。

- [gui-chat-protocol の README](https://github.com/receptron/gui-chat-protocol) — 規格を定める npm パッケージの説明です。MulmoKit と Mulmo App の用語の定義、作り方、動かせるアプリの一覧が載っています
- [spec/PLUGIN_RUNTIME.md](https://github.com/receptron/gui-chat-protocol/blob/main/spec/PLUGIN_RUNTIME.md) — Mulmo App がアプリ側から何を受け取れるかを定めた仕様です
- [create-mulmoclaude-plugin の README](https://www.npmjs.com/package/create-mulmoclaude-plugin) — Mulmo App の雛形を作るコマンドの説明です
- [MulmoClaude](https://github.com/receptron/mulmoclaude) と [MulmoTerminal](https://github.com/receptron/mulmoterminal) の README — Mulmo App を動かすアプリ側の説明です

確認した時点の版は、gui-chat-protocol が 2.3.0、create-mulmoclaude-plugin が 0.2.0 です。

## gui-chat-protocol のおさらい

AI に仕事を頼むと、AI は必要に応じて道具を呼びます。これを tool call と呼びます。普通の tool call では、道具はテキストを返し、AI がそれを読んで返事に混ぜます。

gui-chat-protocol は、この戻り値にもう1つ荷物を足す規格です。道具の戻り値 `ToolResult` が、AI が読む `message` と、画面が読む `data` の2つを持ちます。`data` にはどの画面で描くかを示す `type` が付いていて、グラフならグラフが、入力フォームならフォームがチャットの中に描かれます。

AI から見ると、道具を呼んでテキストを受け取るという流れは変わりません。描画のための口が1つ増えているだけです。

## 呼び名が変わった

この規格で作るものは、これまでプラグインと呼ばれていました。README では、いまは次の3つの言葉で整理されています。

| 言葉 | 何か |
|---|---|
| Mulmo App | この規格で作った1つのアプリ。表計算、ToDo、グラフ、会計など。AI が道具として呼び、チャットの中に画面で答える |
| MulmoKit | Mulmo App を作るための道具一式 |
| ホスト | Mulmo App を読み込み、その道具の定義を AI に渡し、結果を描くアプリ |

MulmoKit の中身は3つの npm パッケージです。

- `gui-chat-protocol` — 規格そのもの。型定義と、Vue と React 向けの型
- `create-mulmoclaude-plugin` — 雛形を作るコマンド
- `@mulmoclaude/core` — 共通の部品

コードの中では今もプラグインという名前が残っています。型の名前（`ToolPlugin`、`ToolPluginCore`）、仕様書の名前、パッケージ名（`@mulmoclaude/<name>-plugin` など）は変わっておらず、README には、このリポジトリではプラグインと Mulmo App は同じものを指すと書かれています。

## 今までは、部品がアプリの中にあった

冒頭の書き直しが起きる理由は、画面と道具がそれを載せるアプリの持ち物になっていることにあります。チャットツールのボットはそのチャットツールの書き方で作り、AI チャットの拡張はその AI チャットの書き方で作るので、載せる先を変えると全部が使えなくなります。

gui-chat-protocol は、この持ち物の関係を逆にするために作られました。規格が先にあって、Mulmo App もホストもその規格だけを見ます。README には、規格が両者のあいだの契約なので、一度書いた Mulmo App は一覧にあるどのホストでも動く、と書かれています。

## いま動くホスト

README に載っているホストは3つです。

MulmoClaude は、自分のパソコンで育てる AI アシスタントです。Claude Code Agent SDK の上に作られていて、記憶もデータもアプリも作業フォルダの中の普通のファイルとして残ります。wiki、会計、グラフ、フォーム、Markdown、HTML などの Mulmo App を最初から持っていて、npm から追加で読み込むこともできます。

MulmoTerminal は、Claude Code や Codex をいくつも並べて動かせるブラウザのターミナルです。それぞれの枠の中の AI が Mulmo App を呼べるので、答えがテキストだけでなく、グラフやフォームや HTML のページになります。`@mulmoclaude/*` の Mulmo App 一式を同梱しています。

MulmoChat は、音声で話すチャットの研究用の試作です。

この中で MulmoClaude と MulmoTerminal は、作業フォルダの中の同じ記録ファイル（`plugins/plugins.json`）を読みます。README には、片方で入れた Mulmo App はもう片方でも使える、と書かれています。

## ホストから受け取れるもの

Mulmo App の書き方には、ファクトリ形と呼ばれる形があります。`definePlugin` に関数を渡すと、ホストがその Mulmo App 専用の道具箱を作って引数に入れてくれます。

```ts
import { definePlugin } from "gui-chat-protocol";

export default definePlugin((runtime) => {
  return {
    TOOL_DEFINITION: {
      type: "function" as const,
      name: "myTool" as const,
      description: "…",
      parameters: { /* … */ },
    },
    async myTool(args: unknown) { /* … */ },
  };
});
```

`TOOL_DEFINITION` が AI に渡る道具の説明で、その `name` と同じ名前の関数が、AI に呼ばれたときに実際に動く処理です。仕様では、引数の中身は Mulmo App の側で確かめることになっていて、Zod などで検査する例が示されています。

`runtime` に入っているものは、仕様の `PluginRuntime` に定められています。

- `files` — ファイルの読み書き。自分専用の `data` と `config`、ユーザーがファイル一覧から見られる共有の `artifacts` の3か所に分かれています。パスはホストが正規化し、決められた場所の外に出るものは拒否されます
- `fetch` / `fetchJson` — ネットワークの読み出し。初期値10秒の時間切れと、接続先を絞る指定が付いています。型の付いた結果を受け取る形では、受け取った JSON を確かめる関数を渡すことが必須です
- `pubsub` — 画面側への通知。チャンネル名にはホストが Mulmo App ごとの接頭辞を付けるので、他の Mulmo App の通知と混ざりません
- `log` — ホストのログに流す口です
- `locale` — ホストが判定した言語です

画面側の Vue のコンポーネントでは `useRuntime()` で、通知の受け取り、自分のサーバー側の処理を呼ぶ `dispatch`、外部リンクを開く `openUrl` などが使えます。

ファイルの置き場所や通信の作法をホストが用意するので、Mulmo App の側はやりたい処理と画面だけを書けばよい、というのがこの形の考え方です。

## 作って試す

README は、空のフォルダからではなく雛形から始めるように書いています。動かすには Node.js が要ります。MulmoClaude と MulmoTerminal は、どちらも Node.js 24.15 以降を求めています。

コマンドは、Windows なら PowerShell、Mac ならターミナルで打ちます。

```bash
npx create-mulmoclaude-plugin my-app
cd my-app
yarn install
yarn build
```

雛形は、数を数えるだけの見本の Mulmo App です。サーバー側の `src/index.ts`、AI に渡す道具の定義を両側で共有する `src/definition.ts`、画面の `src/View.vue`、英語と日本語の訳語の表、ビルドと lint の設定まで入っています。見本の処理を、自分のやりたいことに置き換えていきます。

できたものをホストで試す方法は2通りです。

MulmoTerminal では、枠の中の AI に Mulmo App を一緒に作りたいと頼むか、設定画面の Installed plugins にある Make a plugin を押します。`mulmoterminal-plugin-create` というスキルが、何のためのアプリかを聞き、雛形を作り、ビルドして作業フォルダに入れ、呼び出して画面を開くところまで進めます。手で入れる場合は次のとおりで、動いているサーバーは再起動なしで読み込みます。

```bash
npm pack
npx mulmoterminal@latest plugin add ./my-app-0.1.0.tgz --yes --cwd <作業フォルダ>
```

MulmoClaude では、作業中のフォルダをそのまま読み込ませます。

```bash
yarn dev                                        # 保存のたびに dist/ を作り直す
mulmoclaude --dev-plugin /abs/path/to/my-app    # 別のターミナルで
```

画面の変更はブラウザが自動で読み直します。サーバー側の `src/index.ts` を変えたときは、`mulmoclaude` の再起動が要ります。

公開するときは npm に出すか、GitHub のリリースに置きます。雛形には、タグを打つとビルドしてリリースに添付するワークフローが入っています。

## 2つの形がある

ここは迷いやすいところなので、README の書き方のまま紹介します。

gui-chat-protocol には、ファクトリ形のほかに `{ plugin }` オブジェクト形という書き方があります。既定のエクスポートとして `{ plugin }` を出し、その中に道具の定義と処理と画面のコンポーネントを持たせる形で、README の例や MulmoChat はこちらを使っています。

この形は、ホストが自分のビルドに Mulmo App を取り込む場合のためのものです。MulmoClaude と MulmoTerminal は、インストールされたパッケージからこの形を読みません。この2つのホストで動かすなら、ファクトリ形か、`TOOL_DEFINITION` と道具の名前の関数を名前付きでエクスポートする形にする必要があります。雛形はファクトリ形で出力されるので、雛形から始めればこの点で詰まることはありません。

## お金のこと

gui-chat-protocol、MulmoClaude、MulmoTerminal は、どれも MIT ライセンスで無料です。

ただし、中で動く AI には別にお金がかかります。MulmoClaude は Claude Code Agent SDK の上に作られていて、MulmoTerminal は Claude Code や Codex を動かす道具です。Claude Code を使うには Claude の有料プランが要り、無料プランには含まれていません。Codex を使う場合も、OpenAI 側の契約が要ります。

## 書き手の意見

ここからは資料ではなく、書き手の考えです。

チャットの中に画面を出すこと自体は、ほかの仕組みでもできます。README にも、どのアプリでもこの規格を実装できると書かれていて、自前のホストを作る手順が載っています。そのうえで MulmoKit を選ぶ理由があるとすれば、データがホストではなく作業フォルダのファイルに残ることと、MulmoClaude と MulmoTerminal のあいだで入れた Mulmo App がそのまま共有されることだと思います。ホストを乗り換えても、アプリとデータが手元に残るからです。

一方で、テキストで足りる仕事のほうが多いのも確かです。項目の多い入力や、表やグラフで見たいデータのように、形のあるものを扱うときに効く仕組みです。

## まとめ

載せる場所が変わるたびに道具を作り直すのは、画面と道具がそれを載せるアプリの持ち物だったからです。gui-chat-protocol はその関係を逆にする規格として作られ、いまは雛形と共通部品を合わせた MulmoKit の一部になりました。それで作るアプリが Mulmo App で、MulmoClaude と MulmoTerminal のどちらでも動きます。

試すなら `npx create-mulmoclaude-plugin my-app` から始めて、MulmoTerminal の枠の中の AI に一緒に作ってもらうのが一番手早い方法です。

- [gui-chat-protocol](https://github.com/receptron/gui-chat-protocol)
- [create-mulmoclaude-plugin](https://www.npmjs.com/package/create-mulmoclaude-plugin)
- [MulmoClaude](https://github.com/receptron/mulmoclaude) — `npx mulmoclaude@latest`
- [MulmoTerminal](https://github.com/receptron/mulmoterminal) — `npx mulmoterminal@latest`
