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
- [MulmoTerminal のガイド「プラグインを入れる」](https://www.mulmoterminal.com/guide/ja/installed-plugins.html) — Mulmo App の入れ方、使える枠、データの置き場所の説明です
- [MulmoTerminal のガイド「Mulmo App と MulmoKit」](https://www.mulmoterminal.com/guide/ja/mulmo-apps.html)と[「コレクションからアプリにする」](https://www.mulmoterminal.com/guide/ja/from-collection.html) — 最初から入っている Mulmo App の一覧と、コレクションとの関係の説明です
- [スキル `mulmoterminal-plugin-create`](https://github.com/receptron/mulmoterminal/blob/main/server/skills/mulmoterminal-plugin-create/SKILL.md) — MulmoTerminal の中の AI が Mulmo App を作るときに従う手順書です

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

## MulmoTerminal を用意する

ここからは、MulmoTerminal で Mulmo App を作って使うまでを、MulmoTerminal の[ガイド](https://www.mulmoterminal.com/guide/ja/installed-plugins.html)と、作る作業を受け持つスキル `mulmoterminal-plugin-create` の中身に沿って紹介します。

MulmoTerminal は、パソコンに入れてブラウザで開いて使います。Node.js 24.15 以降が要ります。Windows なら PowerShell、Mac ならターミナルで次のように打ちます。

```bash
npx mulmoterminal@latest
```

起動すると `Workspace: …` と作業フォルダが表示されます。入れた Mulmo App の記録 `plugins/plugins.json` も、Mulmo App が保存するデータも、この作業フォルダの中に置かれます。作業フォルダは `--cwd` で渡したフォルダ、環境変数 `CLAUDE_CWD`、どちらも無ければ実行したフォルダ、の順で決まります。MulmoClaude と Mulmo App を共有したいときは、ガイドのとおり MulmoClaude と同じフォルダ（変えていなければ `~/mulmoclaude`）を `--cwd` で渡して起動します。

## MulmoTerminal で作る

作り方は、AI に頼むだけです。作業フォルダで開いた Claude Code の枠に「Mulmo App を一緒に作りたい」と頼むか、設定 → モデルとサーバ → 入れたプラグイン にある「プラグインを作る」を押します。

![MulmoTerminal の設定画面にある「プラグインを作る」ボタンと、プラグインを足す入力欄](/images/mulmokit-mulmo-app/make-plugin.png)
*出典: MulmoTerminal ガイド*

どちらでも、`mulmoterminal-plugin-create` というスキルが動きます。スキルには、相手がエンジニアとは限らないので、コードの話ではなく何に使うものかを聞くように書かれています。質問は1回に1つずつで、次のことを順に聞かれます。

1. AI がどんなときにこれを呼べばよいか
2. 呼ぶときに何を教えてもらう必要があるか
3. 何を答えて、画面には何を出すか
4. 何かを保存するか、画面にボタンを置くか
5. 外のサービスを呼ぶか、それに鍵が要るか
6. パッケージの名前と道具の名前、画面の言語

聞き終わると、決まった内容が1画面にまとめて示され、了承するまでは何も書かれません。了承すると、AI が次の作業を進めます。

- `npx create-mulmoclaude-plugin@latest` で雛形を作り、見本の処理を聞いた内容に置き換える
- `yarn typecheck`、`yarn lint`、`yarn build` を通す。lint の設定は `node:fs` や `console`、素の `fetch` を使うと止めるので、ファイルや通信はホストから受け取った `runtime` を通すことになります
- `npm pack` で固めて、`npx mulmoterminal@latest plugin add` で作業フォルダに入れる
- 入ったことを確かめて、AI 自身が実際の入力で呼んでみる

動いている MulmoTerminal は、少しすると入れたものを読み直します。すでに動いている Claude Code には道具の一覧が変わったことが伝わるので、同じ枠のまま新しい道具を呼べます。

直したいところがあれば、そのまま枠の中で頼みます。スキルには、変更のたびにビルドから入れ直し、試し直すところまでを繰り返すように書かれています。

AI に任せず手で作るときも、手順は同じです。雛形は、数を数えるだけの見本の Mulmo App です。サーバー側の `src/index.ts`、AI に渡す道具の定義を両側で共有する `src/definition.ts`、画面の `src/View.vue`、英語と日本語の訳語の表、ビルドと lint の設定まで入っています。

```bash
npx create-mulmoclaude-plugin my-app
cd my-app
yarn install
yarn build
npm pack
npx mulmoterminal@latest plugin add ./my-app-0.1.0.tgz --yes --cwd <作業フォルダ>
```

`--cwd` を付けないと、コマンドを打ったフォルダの記録を書き換えてしまい、MulmoTerminal からは見えません。

## MulmoTerminal で使う

使い方も、頼むだけです。入れた Mulmo App でできることを AI に頼むと、AI がその道具を呼び、結果が枠の横の Canvas に画面として描かれます。ガイドには、天気の Mulmo App を呼んだときの画面が載っています。

![ワークスペースの枠から天気の Mulmo App を呼び、右の Canvas に気温のグラフと予報のカードが出ているところ](/images/mulmokit-mulmo-app/canvas.png)
*出典: MulmoTerminal ガイド*

どの枠で使えるかは、ガイドに表があります。作業フォルダで開いた Claude、Codex、Copilot の枠では、何もしなくても使えます。別のプロジェクトのフォルダで開いた枠では、起動の画面で Installed plugins (plugins MCPs) をオンにしたときだけ使えます。シェルの枠では使えません。

すでに動いていた Claude Code 以外の AI（Codex など）は、起動したときの道具の一覧のままです。新しく入れた Mulmo App を使うには、新しい枠を開き直します。

人が作った Mulmo App を入れるときは、設定 → モデルとサーバ → 入れたプラグイン の「プラグインを足す」に npm のパッケージ名か `github:owner/repo#タグ` を入れて「確かめる」を押し、中身を確かめてから「入れる」を押します。コマンドなら次のとおりです。

```bash
npx mulmoterminal@latest plugin add @gui-chat-plugin/weather
npx mulmoterminal@latest plugin add github:owner/repo#v1.0.0
```

ガイドは、入れた Mulmo App は人の書いたコードなので、信頼できるものだけを入れるように書いています。MulmoTerminal は入れた道具を確認なしで動かす一覧には入れませんが、AI の多くは何についても確認しない設定で起動されているので、入れることは AI にそれを動かさせることだと考えてください、という説明です。道具は MulmoTerminal のサーバーの中で動きます。

## 人に配る

作った Mulmo App を人に渡したいときも、枠の中で頼めば続きをスキルが進めます。npm のアカウントが無ければ GitHub のリリースを勧めるように書かれていて、リポジトリを作る、push する、タグを打つといった、何かを作ったり公開したりする手前では、毎回何をするかを示して了承を待ちます。

雛形には、`v` で始まるタグを打つとビルドして `.tgz` をリリースに添付するワークフローが入っています。受け取る側は、そのリリースを指定して入れます。

```bash
npx mulmoterminal@latest plugin add github:<owner>/<repo>#v<版>
npx mulmoclaude@latest plugin add github:<owner>/<repo>#v<版>
```

npm に出す場合、`npm publish` はログインとワンタイムコードを求めるので、AI ではなく自分で打つことになります。

## MulmoClaude で作るとき

MulmoClaude では、作業中のフォルダをそのまま読み込ませます。

```bash
yarn dev                                        # 保存のたびに dist/ を作り直す
mulmoclaude --dev-plugin /abs/path/to/my-app    # 別のターミナルで
```

画面の変更はブラウザが自動で読み直します。サーバー側の `src/index.ts` を変えたときは、`mulmoclaude` の再起動が要ります。

## 2つの形がある

ここは迷いやすいところなので、README の書き方のまま紹介します。

gui-chat-protocol には、ファクトリ形のほかに `{ plugin }` オブジェクト形という書き方があります。既定のエクスポートとして `{ plugin }` を出し、その中に道具の定義と処理と画面のコンポーネントを持たせる形で、README の例や MulmoChat はこちらを使っています。

この形は、ホストが自分のビルドに Mulmo App を取り込む場合のためのものです。MulmoClaude と MulmoTerminal は、インストールされたパッケージからこの形を読みません。この2つのホストで動かすなら、ファクトリ形か、`TOOL_DEFINITION` と道具の名前の関数を名前付きでエクスポートする形にする必要があります。雛形はファクトリ形で出力されるので、雛形から始めればこの点で詰まることはありません。

## コレクションとの違い

MulmoTerminal と MulmoClaude には、コレクションという機能もあります。本棚や出欠表のような記録の集まりを、AI と話すだけで作れる機能で、どちらもデータを画面で扱うので混同しやすいところです。

MulmoTerminal のガイドでは、コレクションを表示し操作する部分そのものが、最初から入っている Mulmo App の1つとして挙げられています。本棚や出欠表といった個々のコレクションは、その Mulmo App が扱う定義とデータのほうに当たります。

| | コレクション | Mulmo App |
|---|---|---|
| 正体 | 作業フォルダに置かれる定義とデータ。項目の形（`schema.json`）、AI への説明（`SKILL.md`）、記録（`records.jsonl`）、ビューとアクションのテンプレート | コード。npm のパッケージ1つか GitHub のリポジトリ1つで、AI が呼ぶ道具と画面を持つ |
| 作り方 | AI と話すだけ。コードもビルドも要らない | 雛形からコードを書いてビルドし、作業フォルダに入れる。AI に書いてもらえるが、中身はコード |
| 形を変える | 話せばその場で変わる | コードを直し、ビルドと入れ直しをする |
| できること | 記録を集めて見る。表やカレンダーなど、コレクションの画面が用意している形で表示する | 独自の処理や画面、`fetch` での外のサービスの呼び出しなど、コードで書けることなら何でも |
| 人に渡す | レジストリから取り込んでもらう。共有アプリとして、ブラウザで使えるように公開することもできる | `plugin add` で npm か GitHub のリリースから入れてもらう |

記録を集めて見るだけなら、コレクションで足ります。話すだけで作れて、すぐに形を変えられるのが強みです。計算や外部の API のような決まった処理を持たせたいとき、コレクションの画面にない見せ方が要るとき、道具として人に配りたいときは、Mulmo App にすることになります。

もう1つ、ガイドには「コレクションからアプリにする」という機能があります。試験中の設計図という機能の一部で、コレクションを元に、自分の PC や Firebase、Cloudflare、Supabase で動く独立したアプリを作ります。できあがるのは自分のコードとして持つアプリで、Mulmo App ではありません。元のコレクションとは同期されないので、行き先が違うことに注意してください。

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
