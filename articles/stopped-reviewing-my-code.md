---
title: "1日500コミットは、もう読めない ── だからコードレビューをやめた"
emoji: "🚦"
type: "tech"
topics: ["ClaudeCode", "AI", "テスト", "CI", "vibecoding"]
published: true
publication_name: "singularity"
---

最近、マージボタンを押すとき、僕はその diff を読んでいないことのほうが多くなりました。

**コードレビューをしていません。** 場合によっては、動作確認もしていません。

こう書くと無責任に聞こえると思います。実際、少し前の僕がこれを読んだら「そんなの事故るに決まってる」と言ったはずです。

でも、事故っていないのです。簡単なバグは、ほぼ出ません。

なぜかというと、**レビューでしか捕まらないものを、先に減らしたから**です。この記事は、その「先に減らす」ために何を整えたかの話です。

エージェントを並列で回すようになって、コミットは1日500を超えました。この数字自体は、正直かなり気に入っています。

ただ、この記事はその自慢ではなく、**その量を自分が読めなくなった後の話**です。読む時間が足りなくなった人間が、読まずに済ませるために何をしたか。動機としては、わりと後ろ向きなところから始まっています。

:::message
**先に言っておくと、この記事は「真似してもらう」ために書いています。**

出てくる設定はすべて、公開しているリポジトリで**実際に動いているもの**です。閾値ひとつ、コメント1行まで、その場の思いつきではなく理由があって今の値になっています。行番号付きのリンク（📎）を張ってあるので、**上から順に読む必要はありません**。

**使えそうなところだけコピーして持っていってください。同じ設定を入れれば、同じように動くはずです。**
:::

## 前提：人間のレビューはスケールしない

少し前、[ターミナルを自作したら、1日のコミット数が500を超えて、生産性がバグった話](https://zenn.dev/singularity/articles/diy-terminal-500-commits)という記事を書きました。この記事は、その続きにあたります。

並列でエージェントを走らせると、書かれるコードの量が人間の読める速度を軽く超えます。

問題は量そのものではありません。**量に対して、自分の読む速度が追いつかなくなった**ことでした。

このとき、選択肢は2つしかありません。

1. 生成を減らして、読める量に合わせる
2. **読まなくても壊れないようにする**

僕は2を選びました。そして2を選ぶというのは、精神論ではなく、**「壊れたら赤くなって止まる」を積み上げる作業**でした。

以下、実際に [MulmoTerminal](https://github.com/receptron/mulmoterminal) / [MulmoClaude](https://github.com/receptron/mulmoclaude) で動いているものを、設定ファイルごと紹介します。どちらも MIT で公開しています。

---

## ① CLAUDE.md — 規約を人の記憶ではなくファイルに置く

まず、エージェントに渡す規約です。置き場所は**2層**あります。

- **グローバル**（`~/.claude/CLAUDE.md`）— 全プロジェクトに効くルール
- **リポジトリ固有**（各リポジトリの `CLAUDE.md`）— そのリポでしか通用しない事実

グローバル側は公開してあります。この記事に出てくる規約は、だいたいこの中にあります。

https://github.com/isamu/claude

### 正直に言うと、リポジトリ側はほとんど要りません

[MulmoTerminal](https://github.com/receptron/mulmoterminal) のリポジトリにも `CLAUDE.md` があります。46行の短いものですが、これは**別のエンジニアが書いたもの**で、**僕自身はほぼ使っていません**。中身の大半が、僕のグローバル側にすでに入っているからです。

なぜそうなるかというと、**開発スタックをほぼ揃えているから**です。

yarn、TypeScript、[Vitest](https://vitest.dev)、同じ [ESLint](https://eslint.org) 構成、同じ CI の形、同じテストの置き方。プロジェクトが違っても、中身の作法は変わりません。**作法が変わらないなら、規約をプロジェクトごとに書く理由がない。**

結果として、リポジトリ側に本当に書く価値があるのは、**ディレクトリ構成くらいしか残りません。**

```markdown
- `common/` — code shared by server and UI. Both tsconfig include it, so a value
  or wire type that BOTH sides decide from belongs here — never mirrored into
  `server/` and `src/` with a "keep the two copies in sync" comment.
```

📎 [`CLAUDE.md#L27-L32`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/CLAUDE.md#L27-L32)

「どこに置くか」と「なぜそこなのか」。これはリポジトリごとに違うので、ここだけは書く意味があります（ちなみにこの例は「同期を保つこと」というコメント付きのコピーを**禁止**しています。あれは、いつか必ず片方だけ直されるので）。

もう1つ、書く価値があるとしたら**そのリポでしか起きない罠**です。たとえば MulmoTerminal には、型チェックのコマンドが3つに分かれているという事情があります。

```markdown
- `yarn typecheck` — **App code only — it does NOT compile the specs.**
- `yarn typecheck:server` / `yarn typecheck:test` — CI runs these too.
  Change a shared type and run **all three**:
  `yarn typecheck` alone passes while CI fails.
```

📎 [`CLAUDE.md#L15-L19`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/CLAUDE.md#L15-L19)

ローカルで通ったのに CI で落ちる、というやつです。ただ、これも見方を変えれば「**tsconfig の分割がまだ揃っていない**」というだけの話で、揃えられるなら書かずに済みます。

### リポジトリ側が厚くなったら、それはスタックが揃っていないサイン

だから、僕はこう考えるようになりました。

**リポジトリごとの `CLAUDE.md` が長くなってきたら、規約が足りないのではなく、揃え方が足りない。**

同じ注意書きを3つのリポジトリに書き写しているなら、書き写すより先に、スタックのほうを合わせたほうが早い。規約は増やすものではなく、**書かなくて済むように環境を寄せていくもの**だと思っています。

長い規約は読まれません。これは人間の話ではなく、**AI についても同じ**です。数百行の憲法を書いても、実際に効くのは「毎回必ず踏む数行」だけでした。

### 誰のために書いているのか

1つ強調しておきたいのですが、**ここに書いてあることは、基本的に全部 AI にやらせるためのものです。**

人間が読んで守るためのコーディング規約ではありません。「pure 関数に切り出せ」も「重複を消せ」も「テストが本当に落ちるか確かめろ」も、**書いた本人である僕がやることは想定していない**。エージェントに渡す指示です。

だから書き方も変わります。人間向けの規約なら「〜すること」で終わりますが、AI 向けなら**いつ読むか**（`Read before writing tests`）と**何をすればいいか**まで書き切る必要がある。行間を読んでくれることを期待した書き方は、一切通用しません。

逆に言うと、**人間が読んで守る前提を捨てた瞬間、規約はいくら細かくても構わなくなります**。この記事の後半に出てくる「人間なら耐えられない厳しさ」の話は、ここから始まっています。

### グローバル側は「短い本体＋深いドキュメント」

そのぶん、重みは全部グローバル側に乗ります。そしてこちらは、放っておくと膨らみます。全プロジェクトの作法が集まる場所なので、書きたいことがいくらでもある。

なので、**本体には1行のポインタだけ置いて、詳細は `docs/` に逃がしています**。

```markdown
- Full unit-test pattern checklist, golden tests, and the designing-for-testability
  rules → `docs/testing.md`. Read before writing or refactoring tests.
- Windows-only traps (`fs.watch`, `path.resolve`) → `docs/windows-gotchas.md`
  — MUST read before debugging a Windows failure.
```

📎 [`isamu/claude CLAUDE.md#L168-L169`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/CLAUDE.md#L168-L169)

いま置いてあるのはこの5つです。

| ファイル | 中身 |
|---|---|
| [`docs/testing.md`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/testing.md) | テストパターンの網羅リスト、テスタビリティのための設計 |
| [`docs/debugging-methodology.md`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/debugging-methodology.md) | バグの「家系図」マトリクス、ルールの横断掃除 |
| [`docs/windows-gotchas.md`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/windows-gotchas.md) | Windows 固有の罠 |
| [`docs/cross-platform-ci.md`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/cross-platform-ci.md) | 3 OS 対応の書き方 |
| [`docs/web-debugging.md`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/web-debugging.md) | ブラウザを手で操作するときの手順 |

ポイントは、ポインタに「いつ読むか」を添えることです。`Read before writing tests` `MUST read before debugging a Windows failure`。こう書いておくと、エージェントは必要なときだけ深いほうを開きます。

常に全部を読ませようとすると、結局どれも効かなくなります。**規約は、量ではなく「踏む確率」で効きます。**

---

## ② ESLint — 「大きすぎる」「複雑すぎる」を機械が拒否する

これが、レビューを手放せた最大の理由かもしれません。

考えてみると、**コードレビューで僕が言いたくなることの大半は、機械が言えること**でした。長い。ネストが深い。引数が多い。分岐が多すぎる。

なので、全部 error にしました。

```js
{
  rules: {
    "max-lines-per-function": ["error", { max: 60, skipBlankLines: true, skipComments: true }],
    complexity: ["error", 20],
    "max-depth": ["error", 4],
    "max-params": ["warn", 6],
    "max-nested-callbacks": ["error", 4],
  },
}
```

📎 [`eslint.config.js#L77-L87`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/eslint.config.js#L77-L87)

加えて [`eslint-plugin-sonarjs`](https://github.com/SonarSource/SonarJS/tree/master/packages/jsts/src/rules) の **cognitive-complexity を error**（閾値15）にしています。循環的複雑度より、人間の読みにくさに近い指標です。

[MulmoClaude](https://github.com/receptron/mulmoclaude) 側はもう少し厳しく、`max-lines-per-function` が **50**、`complexity` が **15** です。

📎 [`mulmoclaude eslint.config.mjs#L270-L282`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L270-L282)

### 大事なのは「例外の作法」

厳しくすると、必ず正当な例外が出ます。ここで `// eslint-disable` を許すと、規約は死にます。

なので、**例外はインラインで消さず、設定ファイルに理由付きで置く**ようにしています。

MulmoTerminal では、Vue コンポーネントの `<style>` ブロックを ESLint で禁止しています（スタイルは [Tailwind](https://tailwindcss.com) ユーティリティで書く）。その上で、どうしても書けないものだけを許可リストに入れています。

```js
{
  // Scoped-CSS allowlist. Each entry is something Tailwind utilities cannot express;
  // keep the reason current, and delete the entry when the reason goes away.
  files: [
    "src/components/Sidebar.vue",       // @keyframes — the "thinking" spinner ring
    "src/components/GuiPanel.vue",      // `.frame + .frame` sibling-combinator spacing
    "src/components/FilesOverlay.vue",  // :deep into CodeMirror's injected root
    // ...
  ],
  rules: { "vue/no-restricted-block": "off" },
}
```

📎 [`eslint.config.js#L43-L57`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/eslint.config.js#L43-L57)

**1行につき1つの理由**が書いてあります。そして「理由が消えたらエントリも消せ」と書いてある。

こうしておくと、半年後に見返したときに「これはまだ必要か？」を判断できます。インラインの `eslint-disable` には、これができません。

同じ思想で、`max-params` だけは `warn` のままにしてあります。設定ファイルにその理由が書いてあります。

```js
// All ERRORS except max-params, which stays WARN for its one intentional offender:
// spawnClaudePty's 7 params (hot path, not worth churning 5 call sites into an
// options object) — flip it to error once resolved.
```

📎 [`eslint.config.js#L77-L80`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/eslint.config.js#L77-L80)

「今は妥協している。理由はこれ。解消したら error にする」——**妥協にも期限と条件を書く**。

### sonarjs も入れて、かなり厳しめにする

サイズと複雑さだけでは足りません。プリセットの入れ方は、両リポジトリともこうです。

```js
export default [
  js.configs.recommended,
  ...tseslint.configs.strict,        // ← recommended ではなく strict
  ...pluginVue.configs["flat/recommended"],
  sonarjs.configs.recommended,       // sonarjs は recommended が最上位
  security.configs.recommended,      // security も同じ
  // ...
];
```

📎 [`eslint.config.js#L9-L15`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/eslint.config.js#L9-L15)

**[typescript-eslint](https://typescript-eslint.io) は `strict` を選んでいます。** `recommended` との差は、`any` まわりや非 null アサーションのような「動くけれど後で困る」書き方を error にするかどうかです。

そして `sonarjs` と `security` が `recommended` なのは、**手加減ではありません**。この2つには **strict プリセットがそもそも存在せず、`recommended` が全部**です。

| プラグイン | 選んでいる設定 | 選べる設定 |
|---|---|---|
| typescript-eslint | **`strict`** | recommended / **strict** / strictTypeChecked / all |
| eslint-plugin-sonarjs | `recommended` | **`recommended` のみ** |
| [eslint-plugin-security](https://github.com/eslint-community/eslint-plugin-security) | `recommended` | **`recommended` のみ** |

つまり**入れられるものは入れきった状態**で、その上で個別にさらに締めています。

| ルール | 何を捕まえるか |
|---|---|
| [`sonarjs/cognitive-complexity`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L303) | 循環的複雑度より「人間の読みにくさ」に近い指標 |
| [`sonarjs/no-ignored-exceptions`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L296) | catch して握りつぶしている箇所 |
| [`sonarjs/assertions-in-tests`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L321) | **アサーションのないテスト** |

最後のものが個人的に好きです。設定ファイルにこう書いてあります。

> assertion-less test can't slip in unnoticed — reviewers caught them by eye before, CI enforces it now.

**「今までは人間が目で見つけていたものを、CI がやる」。** この記事で言いたいことが、この1行に詰まっています。

外すルールにも理由を書きます。MulmoTerminal では `sonarjs/no-os-command-from-path` を `bin/` でだけ切っています。**ユーザーがインストールした CLI（claude / gh / tmux / codex / git）を PATH から起動するのがこのツールの仕事**なので、このルールは前提そのものと喧嘩するからです。

### 型を、もう一つの規約として使う

そして型です。ここが一番大事だと思っています。

`CLAUDE.md` が自然言語で書いた規約なら、**型は機械が強制する規約**です。そして僕が diff を読まなくなった以上、**読む役を型にやってもらう**しかありません。

なので、逃げ道を塞いでいます。

| ルール | 設定 |
|---|---|
| [`@typescript-eslint/no-explicit-any`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L193) | error |
| [`@typescript-eslint/no-non-null-assertion`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L213) | error |
| [`@typescript-eslint/consistent-type-assertions`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L258) | error |

加えて、グローバルの `CLAUDE.md` 側にこう書いてあります。

- `as` によるキャストは使わない。**型ガード**（`const isXxx = (x: unknown): x is Type => ...`）を書く
- [Zod](https://zod.dev) スキーマからは `z.infer<typeof schema>` で導出する。**同じ型を二重に定義しない**
- `any` は使わない
- lint / 型エラーを `eslint-disable` / `@ts-ignore` / `@ts-expect-error` で黙らせない。**根本を直す**

最後の1行がかなり効きます。エージェントは、放っておくと**エラーを消す最短経路**を選びます。`@ts-ignore` は最短経路です。禁止しておかないと、**型が守ってくれる範囲が静かに減っていきます**。

### 型情報を使う lint は「コストに見合うものだけ」

型を本気で使うなら、`projectService` を有効にして **TypeScript のプログラムを丸ごと構築する** lint パスが要ります。ただし重い。設定ファイルに実測が書いてあります。

> that program is the whole cost (measured: five rules cost the same as all 44), and it runs the full scope in ~26s over the untyped pass.

**5ルールでも44ルールでもコストは同じ**。プログラムの構築が全部で、ルールの数はほぼ関係ない。

なのに全部は入れていません。理由もそこに書いてあります。

> The rest of `strictTypeChecked` ... is dominated by style — `restrict-template-expressions` alone accounts for 439 of its 1213 findings — which would bury the two things type information is actually needed for here

1213件のうち439件が、たった1つのスタイルルール。それに埋もれさせないために、**型情報でなければ絶対に捕まえられない2種類**に絞っています。

1. `no-explicit-any` では構造的に見えない `any` —— 型のないライブラリからの値、`JSON.parse()`、`as unknown as T` の二段キャスト
2. 構文ルールでは原理的に捕まえられない間違い —— **`await` の付け忘れ**、同期専用 API に渡された async コールバック、`"[object Object]"` になった文字列化

そしてこの4つは、**バックログをゼロにしてから error に上げて**あります。

```js
"@typescript-eslint/no-base-to-string": "error",
"@typescript-eslint/no-floating-promises": "error",
"@typescript-eslint/no-misused-promises": "error",
"@typescript-eslint/await-thenable": "error",
```

> Drained to zero and ratcheted to `error` — a dropped `await` or an async callback handed to a sync-only API is a real bug, and the backlog for these three is empty, so there is nothing to grandfather. **Re-introducing one now fails CI instead of joining a warning list nobody reads.**

📎 [`mulmoclaude eslint.config.mjs#L525-L575`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/eslint.config.mjs#L525-L575) ／ 運用方針は [`docs/lint-policy.md`](https://github.com/receptron/mulmoclaude/blob/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a/docs/lint-policy.md)

**「誰も読まない警告リストに1件足す」を許さない。** ゼロまで削ってから error に上げる。この「drain してから ratchet する」の考え方は、後で出てくる重複スキャンの話（初日からブロックすると回避の作法が育つ）とちょうど裏表になっています。

### 人間なら耐えられない厳しさが、AI なら成立する

ここまで並べておいて何ですが、**この設定は人間のチームなら3日で緩和 PR が飛んできます**。

関数は60行まで。ネストは4段まで。`any` 禁止。非 null アサーション禁止。キャスト禁止。テストにはアサーション必須。握りつぶした catch は CI が落とす。

人間が書いていたら、「いちいちうるさい」「今それは本質じゃない」となります。実際、昔の僕もそう思っていました。

でも、**書いているのが AI なら文句を言いません**。指摘されたら直すだけです。

これは地味に大きな変化だと思っています。これまで lint の厳しさは、「機械の正しさ」と「開発者の忍耐」のトレードオフでした。**緩めるという判断は、技術的な判断ではなく社会的な判断だった。**

その社会的コストがゼロになったなら、天秤は片側にしか傾きません。

しかも僕にとって、これは贅沢ではなく必需品です。**僕は diff を読んでいないので、うるさく言ってくれる存在がいないと困る。**

### だから、型のない言語をもう選びたくない

同じ理由で、言語の選び方も変わりました。

**静的解析が効かない言語を、なるべく使いたくない。**

型のない言語だと、この記事に書いたことの半分が成立しません。「読まなくても壊れない」の"読まなくても"を支えているのは、結局のところ**書いた瞬間に機械が読んでくれること**だからです。型がないと、その最初の読み手がいなくなる。

昔は「型は書くのが面倒」というコストが確かにありました。今は、**その面倒を払うのが僕ではありません。**

なお、この章で出てきた ESLint と SonarJS を **CI にどう置くか**（何をゲートにして何をレポートにするか、既存の負債をどう返すか）は、[別記事に切り出してあります](https://zenn.dev/singularity/articles/clean-code-ci-for-ai-era)。設定を実際に入れる段になったら、そちらのほうが手順書として使えます。

---

## ③ テスト — できる限り pure 関数にして、エッジケースを潰す

数字から出します。

| | [MulmoTerminal](https://github.com/receptron/mulmoterminal) | [MulmoClaude](https://github.com/receptron/mulmoclaude) |
|---|---|---|
| spec ファイル | **294** | **799** |
| テストケース | **3,373** | — |
| ソースファイル | 407 | — |

ソース1ファイルあたり、だいたい8ケース。多いように見えますが、**エージェントが書いているので、書くコスト自体は安い**のです。高いのは「壊れたことに気づかないコスト」のほうです。

### 設計のほうが本質

テストを増やすより先にやったのは、**テストできる形にする**ことでした。

ルール（フィルタ、並び順、上限、検証、整形、保持期間）は、**それ専用のファイルの pure 関数**に切り出す。ファイル読み書き、プロセス起動、ソケット、HTTP は呼び出し側に残す。

なぜなら、**アプリを起動しないと到達できないルールは、テストされない**からです。

純度を保てない境界では、依存を引数で渡します。`now()`、`isValidId`、`hasTmux`、ホームディレクトリのパス。import 時に時計やプロセスを掴むモジュールは、開発者のマシンに触らずにテストできません。これは「テストしにくい」ではなく**設計の欠陥**だと考えるようにしました。

そして念のため書いておくと、これは**僕が心がけていること**ではありません。**規約に書いてあって、エージェントがそう書きます。**

📎 [`CLAUDE.md#L188`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/CLAUDE.md#L188) ／ 詳細は [`docs/testing.md#L36-L42`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/docs/testing.md#L36-L42)

### 新しいコードだけの話ではない

ここが効きます。同じドキュメントに、こう書いてあります。

> MUST apply this to EXISTING code, not only new code. When touching a large file, look for pure rules already buried in it and extract + test them as part of the work. **"Testable" is a property of the codebase to actively restore**, not a rule that binds only new lines.

テスタブルであることは、**新しい行を縛るルールではなく、コードベースの性質として取り戻し続けるもの**だ、という立て方です。

なので定期的に、**コードベース全体を見直させて、切り出しとリファクタリングをやらせています**。既存の大きな関数の中に埋まっている pure なルールを引き剥がして、テストを付ける。**Claude Code の組み込みコマンド**である `/code-review` や `/simplify` を回すだけです（自作スキルではなく、最初から入っているものです）。

これも、**人間はやりません。**

### カバーするケース

エージェントに書かせるとき、パターンを明示しています。

- 正常系
- エッジケース（変だが妥当な入力）
- コーナーケース（エッジが複数重なる）
- 境界値（最小/最大、off-by-one）
- 空（空文字列、空配列、空オブジェクト）
- null / undefined
- 不正入力（型違い、壊れたデータ）
- エラー（例外が飛ぶべきところ）
- 否定（起きてはいけないこと）
- リグレッション（過去に出たバグ）

### そして、テストが本当に落ちるか確かめる

これは最近やっと習慣になったことですが、**新しいテストは、対象を壊したときに赤くなるかを確認**しています。条件を反転させる、ガードを消す、修正を revert する。赤くなるのを見て、戻す。

壊れたコードでも通るテストは、何か別のものをテストしています。そしてこれは、確認しない限り**永遠に見えません**。

### 何を先にテストするか

優先順位は「**どれだけ静かに失敗するか**」で決めています。

例外を投げる関数は、自分で報告してくれます。怖いのは、**それっぽい間違った値を返す**もののほうです。1つずれたインデックス。バイト数と文字数の取り違え。ずれた日付。大文字小文字が違う拡張子。ゆるすぎるバリデータ。プロトタイプチェーンを読んでしまう検索。

これらはユーザーが気づくまで見えません。だから先に潰します。

---

## ④ DRY — 重複は「気をつける」ではなく機械が数える

重複はメンテコストに直結します。同じロジックが3箇所にあると、修正が3箇所必要で、たいてい2箇所しか直りません。

なので、CI に2本のスキャンを足しています。

- **duplication-scan**（[jscpd（公式）](https://jscpd.dev) / [設定](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/duplication-scan.yaml#L45-L58)）— コピペの検出
- **dead-code-scan**（[knip（公式）](https://knip.dev) / [設定](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/dead-code-scan.yaml)）— どこからも import されていない export、誰も呼ばなくなったヘルパー

面白いのは、**どちらもビルドを落とさない**ようにしてあることです。しかも、方法が違います。

- **dead-code-scan** は明示的に `continue-on-error: true`
- **duplication-scan** は閾値を設定せずに走らせ、結果を SARIF で **Code Scanning に上げる**（＝アラートとして残るが、ジョブは失敗しない）

理由は workflow のコメントに書いてあります。

```yaml
# Reports only — this workflow NEVER fails the build (`continue-on-error`), mirroring
# duplication-scan.yaml:
#   1. knip can't infer every entry point (CLI subcommands spawned via tsx, codegen),
#      so a few false positives are expected. Blocking on day one would just train
#      people to add `// knip-ignore` reflexively.
#   2. knip has no base-branch diffing, so the report is the FULL current inventory,
#      not this PR's delta. It's a review aid, not a gate.
```

📎 [`dead-code-scan.yaml#L9-L19`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/dead-code-scan.yaml#L9-L19) ／ [`continue-on-error は L48`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/dead-code-scan.yaml#L48)

**初日からブロックすると、無視の作法が育つ**。これは ESLint の例外の話とまったく同じ構造です。

ゲートにするか、レポートにするか。この判断を間違えると、せっかく入れた仕組みが「みんなが黙って回避するもの」になります。

ちなみに、ESLint の `no-unused-vars` はファイル**内**しか見ません。重複スキャンはコピペしか見ません。**どこからも呼ばれなくなった export** は、そのどちらにも引っかからない——リファクタが最後の呼び出し元を消したときに残る、典型的な孤児です。knip はその隙間を埋めるために入れました。

:::message
この章（ESLint / SonarJS / jscpd / knip をどう組み合わせ、どれをゲートにしてどれをレポートにするか）だけを取り出して詳しく書いた記事があります。設定を実際に入れるなら、こちらが実装編です。

→ [AIでがんがん書く時代の「きれいなコード」の守り方](https://zenn.dev/singularity/articles/clean-code-ci-for-ai-era)
→ 重複検出だけをさらに掘るなら [jscpd で重複コードを機械的に潰す](https://zenn.dev/singularity/articles/jscpd-dry-detection-mono)
:::

---

## ⑤ CI を mac / Linux / Windows で回す（Windows は daily）

構成はこうなっています。

- **PR ごと**: ubuntu-latest + macOS-latest → [`ci.yml#L10-L18`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/ci.yml#L10-L18)
- **Windows**: 毎日 03:00 JST（＋ main への push）→ [`windows-daily.yaml#L14-L21`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/windows-daily.yaml#L14-L21)

### そもそも、チーム全員が Mac

3 OS で回している一番の理由はこれかもしれません。**僕らのチームには Linux 使いも Windows 使いもいません。**

つまり、Linux / Windows の CI が**唯一の実機**です。手元にない環境のバグは、ローカルでは一生再現できません。

そして、これはリリース前に限らず効きます。**ユーザーからバグレポートが来たときに、そこで再現させられる。** 「Windows で動きません」という Issue に対して、「手元に Windows がないので分かりません」と返さずに済む。CI が、テスト環境であると同時に**再現環境**になっています。

これは正直、想定していなかった副産物でした。3 OS の CI は「品質のため」に入れたつもりだったのに、いま一番効いているのは**サポートのため**だったりします。

### なぜ macOS を PR 毎に回すのか

冗長性のためではありません。**Docker サンドボックスが darwin 限定の機能**なので、Keychain からの認証情報のエクスポート、マウント構築といったコードパスが本当に走るのは macOS ランナーだけだからです。

その理由も、matrix のすぐ上にコメントとして置いてあります。

```yaml
# ubuntu + macOS on every PR. macOS matters here beyond redundancy: the Docker sandbox
# is darwin-gated (sandboxPlatformSupported), so its code paths — Keychain credential
# export/refresh, mount building — only run for real on a macOS runner.
```

📎 [`ci.yml#L10-L18`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/ci.yml#L10-L18)

### なぜ Windows を PR から外したのか

正直に言うと、**遅いからです**。NTFS の tar 展開、Defender、2回目の tsc。全 PR がその時間を払っても、得られるものが釣り合わない。

その代わり、**Windows が何を守っているかを workflow の先頭に書いてあります**。

```yaml
# What it actually guards: server/infra/pty-env.ts branches on PATH casing ("Path"),
# the ";" delimiter and "\" separators; server/infra/resolve-bin.ts resolves a bare
# command name to an .exe on PATH before node-pty sees it (#794), and its spec spawns
# a real PTY here; server/index.ts spawns powershell.exe; and the postinstall runs on
# every install. None of that had ever executed on Windows before this workflow.
```

📎 [`windows-daily.yaml#L1-L16`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/windows-daily.yaml#L1-L16)

「何を守っているか書けるなら、頻度は落としていい」。逆に、**書けないゲートは、たぶん要らないか、要るのに守れていないか、どちらかです**。

Windows は本当に固有の罠が多くて、`fs.watch` が 8.3 短縮パス（`C:\Users\RUNNER~1\…`）でプロセスを丸ごと abort させる（catch できない）とか、`path.resolve("/etc")` が `C:\etc` になって POSIX のパス一覧が静かに全部マッチしなくなるとか、そういう類です。これは daily でも回しておかないと、リリース直前に発見することになります。

### Windows 専用のテストケースを書く

さらに、Windows のためのテストケースを個別に書いています。いま16個の spec ファイルが `win32` を意識したケースを持っています。

目的は「Windows で動くこと」よりも、むしろ**他をいじったときに Windows をデグレさせないこと**のほうが大きい。パス処理や区切り文字は、Linux 前提の"きれいなリファクタ"で簡単に壊れます。そして壊れても、**Mac の上では誰も気づきません**。

書き方にコツがあって、**プラットフォームを引数で渡す**ようにしています。

```ts
expect(namesAWindowsDevice("docs/NUL/readme.md", "win32")).toBe(true);
expect(namesAWindowsDevice("docs\\CON\\readme.md", "win32")).toBe(true);
```

（`NUL` や `CON` は Windows の予約デバイス名で、ファイル名に使えません）

関数の中で `process.platform` を見るのではなく引数で受け取ると、**Windows の挙動を Mac 上でテストできます**。daily の Windows CI を待たずに、手元で赤くできる。

📎 [`test/server/files/pathContainment.spec.ts#L163-L182`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/test/server/files/pathContainment.spec.ts#L163-L182)

これは前に書いた「境界では依存を引数で渡す」の実例でもあります。時計、ホームディレクトリ、プロセス、そして**プラットフォーム**。テストしやすさは、だいたい引数の形で決まります。

---

## ⑥ Claude Code で実装 → Codex がレビュー → OK が出るまで繰り返す

そして、レビュー。ここが一番効いています。

**実装したのと別の AI にレビューさせる。** これだけです。

[Claude Code](https://claude.com/claude-code) が書いて、[Codex](https://github.com/openai/codex) が読む。逆もやります。この**書いた側と読む側を別のモデルにする**というだけのことで、**だいたいの問題点は見つかります**。体感で言うと、ここを入れてからバグらしいバグがほとんど出なくなりました。

同じモデルに自分の書いたコードを読ませても、たいてい「良いと思います」と言ってきます。当然で、同じ判断でそう書いたからです。**別のモデルは、別の前提で読む。** それだけで指摘の質が変わります。

仕組みとしては、GitHub Actions で全 PR に Codex の自動レビューを走らせています。判定は決まったマーカーで返ってきます。

```
CODEX VERDICT: LGTM
CODEX VERDICT: CHANGES REQUESTED
```

📎 [`codex_review.yaml#L215-L220`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/codex_review.yaml#L215-L220)

発火条件は、意図的にゆるくしてあります。

```yaml
# Auto-fire on EVERY PR — including drafts and docs-only diffs.
# Cost is bounded by concurrency.cancel-in-progress (a push burst collapses to one
# review against the final commit) and the Azure deployment SKU's TPM cap.
```

📎 [`codex_review.yaml#L34-L40`](https://github.com/receptron/mulmoterminal/blob/5e8252440ddb7cb5e4df94e9793935fada0d5d9a/.github/workflows/codex_review.yaml#L34-L40)

draft でも docs だけの diff でも走らせています。**「レビューするかどうかを判断するコスト」のほうが、レビュー自体のコストより高い**からです。連続 push は `concurrency` で最新コミットの1回に畳まれるので、無駄打ちにもなりません。

### 余談：レビューを1時間、2人で待っていた話

いまの形になった経緯を書いておきます。わりと間抜けな話です。

そもそも **[CodeRabbit](https://coderabbit.ai/)** を知ったのは、[Yohei Nakajima](https://x.com/yoheinakajima) さん（[BabyAGI](https://github.com/yoheinakajima/babyagi) の作者）のプロジェクトで使われているのを見たのがきっかけでした。PR に AI が勝手にコメントを付けている。「これは何だろう」と思って調べたのが最初です。

当時はまだ、PR が1日に数回しかありませんでした。だから出した PR には**全部コメントが付く**。なんて便利な AI なんだろう、と素直に驚きました。

そこから、PR の量が増えます。

指摘の質は本当に良いのですが、オープンソースの無料プランで使っていたので、**1時間に1回しかレビューが回りません**。1日に数回なら十分だった枠が、**1時間に何本も PR が出るようになった瞬間に足りなくなりました。**

ここが致命的でした。レビューは1往復では終わりません。指摘をもらう → 直す → もう一度見てもらう。**この往復こそが本体**です。ところが1往復するたびに1時間待ち。3往復したら3時間です。

しかもこの「1時間に1回」は、**リポジトリに対して1回**で、人数では増えません。

僕は日本、一緒に作っている中島聡さん（Microsoft で Windows 95 や Internet Explorer を手がけた人で、いまもシアトル在住。**さっき出てきた Yohei さんのお父さん**です）はアメリカ。時差のおかげで作業時間はほとんど重ならないので、普段はそれぞれが自分の番で黙って1時間待つ。それだけでも十分おかしいのですが、**たまたま2人の作業時間が重なった日は、レビュー枠の奪い合い**が始まります。

さらに笑えないのが、**間違ったコミットでトリガーしてしまったとき**です。直す前のコミットにレビューが1回使われて消える。そしてまた1時間。

太平洋をまたいだ2人が、無料枠のリセットを黙って待っている。今思うと笑えます。**サブスク代なんて2人ともすぐ払えるのに、なぜかそれをせずに待っていた。**

さすがにこれは違うだろう、ということで、**まず手元で試しました**。Claude Code から Codex を呼び出すスキルを書いて、ローカルでレビューさせてみたんです。

これが、思ったより調子がよかった。**別のモデルに読ませるだけで、ちゃんと刺さる指摘が返ってくる**。

なら CI でも動くんじゃないか。そう思って Codex の API キーを設定し、ワークフローから回してみました。すると、**まあまあちゃんとレビューが返ってくる**。それで今の形になりました。

（この「手元で回す」用は、いま [`codex-local-review`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/skills/codex-local-review/SKILL.md) というスキルになっています。**ローカル版が先にあって、CI 版は後からついてきました**）

この体験で確信したのですが、**レビューが CI の中で、待ちなしに回ることが、とにかく重要**です。

レビューの価値は1回の指摘ではなく、**往復の回数**にあります。だから1往復のコストが上がると、質そのものが落ちる。「待つのが面倒だから、この指摘は次でいいか」が始まった時点で終わりです。

人間が「レビューして」と頼む工程や、順番待ちが1つでも挟まると、そこで必ず止まります。**push したら勝手にレビューが始まって、戻ってきたら指摘が積まれている。** この形でないと、レビューは自動化の輪に入りません。逆に言えば、輪の中に入れさえすれば、レビューは「待つもの」ではなく「流れてくるもの」になります。

なお CodeRabbit は、いまは **MulmoTerminal / MulmoClaude の両方で動いています**。Codex とは見ている角度が違うので、拾う問題も違う。**使えるなら使ったほうがいいです。**

レビュアーは、数を増やすというより**種類を増やす**のが効きます。同じ穴を3回見るより、違う穴を2回見るほうが価値がある。

### 空港でレビューしていた頃の話

もう1つ、2人しかいないチームには構造的な問題があります。**どちらかが旅行に出ると、人力のレビューが完全に止まる**ことです。

なので以前は、**空港や飛行機の中で PR をレビューしていました**。搭乗を待ちながら diff を開いて、機内の Wi-Fi でコメントを返す。今思うとクレイジーですが、当時はそれしか方法がなかった。レビューできる人間が2人しかいないというのは、そういうことです。

AI レビューが本当に効いたのは、まずここでした。**誰かが移動していても、レビューは止まらない。** 質がどうという以前に、**そこに常にいる**というだけで価値がありました。

そして、これがほんの半年前の話だということに、書いていて自分で驚いています。

空港で PR を開いていた人間が、いまは diff を読んでもいない。**半年で、そこまで来てしまった。**

### ここで一番大事なこと

そうやってレビューを機械に預けると、今度は別の問題が出てきます。

**ボットの指摘を機械的に全部適用してはいけません。**

複数走らせると、**普通に矛盾します**。Codex が「こう書け」と言い、CodeRabbit が逆を言う。両方を満たそうとすると、誰も読めないコードができあがります。

なので運用としては、指摘を分類します。

- **本物の修正** → 直す（＋テストを足す）
- **妥当な nitpick** → 安ければ直す、そうでなければ「意図的」と返す
- **誤検知 / 古い情報** → 確認して、理由を書いて飛ばす

そして最後に、**何を直して何を意図的に飛ばしたかを PR にコメントする**。こうしておくと、人間が後からボットのスレッドを全部読み直さずに済みます。

「OK が出るまで繰り返す」というのは、つまりこの分類を繰り返すということです。

### そのループ自体をスキルにする

とはいえ、この繰り返しを手でやると疲れます。なので**ループそのものをスキルとして書いて**あります（[公開リポジトリ](https://github.com/isamu/claude)の `skills/` 配下）。さっき出てきた「手元で試したスキル」が育ったもので、いまは**3種類**あります。どこで回すかが違います。

- **[`codex-local-review`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/skills/codex-local-review/SKILL.md)** — PR にする前に、作業ツリーや branch の diff を**ローカルで** Codex に読ませる。GitHub を往復しないので速い。「コミット前に一回見てもらう」用です
- **[`codex-cross-review`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/skills/codex-cross-review/SKILL.md)** — **GitHub の PR に対して** `codex exec` を回し、指摘を受け取り、こちらが評価して直し、再レビューを要求する。**最大5イテレーションの安全キャップ**付きで、イテレーションごとに状態ファイルを残します。ループが空回りしたとき、後から「何を言われて何を直したか」を追えるようにするためです
- **[`gh-review-loop`](https://github.com/isamu/claude/blob/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541/skills/gh-review-loop/SKILL.md)** — GitHub 側のボット（Codex の Actions、CodeRabbit など）が**最新コミットに**出したものを読み、直し、push し、再レビューを待つ。`gh pr view` では出てこない**インラインのスレッドまで読む**のがポイントです

そして、マージ条件を明示してあります。

> **全ボットが sign off ＋ CI がグリーン ＋ 人間が確認**

……と書いてはあるのですが、正直に言うと、**最後の「人間が確認」は、最近ほとんど形骸化しています**。ボットが全部 OK を出して CI がグリーンなら、僕はだいたい押すだけです。

そして、**そこも全自動にしたいと思っています。**

怖くないのか、と言われれば、少しは怖い。でも考えてみると、僕が最後に押している「確認」の中身は、**すでに機械が出した結論をなぞっているだけ**です。なぞるだけの工程を人間に残すのは、安心のためであって品質のためではない。

それでもまだ人間を残しているのは、品質の問題ではなく**責任の所在**の問題だと思っています。だから全自動に進むなら、たぶん次にやるべきは「もっと賢いレビュー」ではなく、**「何かあったときに確実に戻せること」**——ロールバックと、後から追える記録——のほうです。そっちが今の宿題です。

### その先：判断そのものを学習させる

もうひとつ考えているのが、**判断の基準そのものを機械に渡す**ことです。

この記事ではずっと「機械に移した」と書いてきましたが、上でやっている分類——ボットの指摘を「本物の修正／妥当な nitpick／誤検知」に振り分けるところ——は、まだ僕がやっています。そしてこの判断は、**過去の自分の判断の積み重ね**でできています。だとしたら、それを学習させた"判断 AI"に寄せられるはずです。

レビューを機械に移し、マージを機械に移し、最後に**判断の基準**を移す。並べてみると、順番としてはこれが自然な気がしています。

---

## 人間が残った場所

ここまで自動化して、僕が手を動かしているのはここだけになりました。

- **UI**（見ないと分からない）
- **複雑なもの**（仕様そのものが怪しいとき）
- **人間がテストするしかないもの**（体験、手触り、通知のタイミング）

言い換えると、僕の仕事は「**読む**」から「**見る**」に変わりました。diff を読むのではなく、動いている画面を見る。

だからでしょうか、最近は「GUI は操作するものではなく、**見るもの**になっていく」と本気で考えるようになりました。エージェントが「やること」を引き受けるほど、画面に残る役割は結果の提示に寄っていく。この話は長くなるので、また別の記事で。

---

## この状態だと、普通のターミナルではもう無理です

ここまで書いてきた仕組みは、全部「**読まなくても壊れない**」ためのものでした。

でも、壊れないことと、**回せる**ことは別です。

エージェントを6本並列で走らせると、ターミナルは6枚になります。どれが終わったのか、どれが自分待ちなのか、6枚のスクロールを目でスキャンして探す。この探す時間は、セッション数に比例して増えます。そして **lint も型もテストも CI も、この問題を1ミリも解決してくれません**。

なので、そこは道具のほうを作りました。**[MulmoTerminal](https://github.com/receptron/mulmoterminal)** —— ブラウザで動くターミナルです。

```bash
npx mulmoterminal@latest
# → http://localhost:34567 が開きます
```

これだけです。Node 22.9+ と `claude` CLI があれば、設定は要りません。インストールしたくなければ `npx` のままで構いません（常用するなら `npm install -g mulmoterminal`）。

`@latest` を付けているのは、npx が前に落としたバージョンをキャッシュから使い回すことがあるからです。開発が速いので、付けておいたほうが確実です。

何をしてくれるかというと:

- **グリッドで全セッションが一望できる。** セルの枠色が状態を表します —— 作業中 / 自分待ち / 完了
- **入力待ちで音が鳴る。** 画面外で詰まったやつが自分から呼んでくる
- **スマホに Web Push。** 散歩中でも、詰まった1本だけ捌ける
- **裏は [tmux](https://github.com/tmux/tmux)。** ブラウザを閉じても、サーバを再起動しても、セッションは生きたまま
- **セルごとに git worktree。** 同じリポジトリを複数のエージェントが同時に触っても衝突しない。グリッドから commit / push / PR まで
- **Claude Code と Codex の両対応**、モデルもセッション単位で選べます

正直に書くと、**この記事に書いた運用は、この道具なしでは回りません**。厳しい lint も、3 OS の CI も、レビューの自動ループも、「並列で走らせている」ことが前提になっているからです。逆に言えば、並列に回し始めた瞬間から、これらは全部必要になります。

MIT です。使い方は[日本語ガイド](https://www.mulmoterminal.com/guide/ja/)にまとめてあります。1コマンドで試せるので、**いま複数のターミナルを行ったり来たりしている人は、一度だけ試してみてください。**

---

## やっていないことのほうが、本質だった

冒頭に戻ります。

僕がレビューをやめられたのは、**頑張ったからではありません**。むしろ逆で、頑張らなくても壊れないようにしたからです。

超人的なエンジニアになったわけでも、手を動かす量が増えたわけでもありません。増えたのは、**壊れたときに勝手に赤くなるものの数**だけです。

変わったのは、ボトルネックの場所です。

- 昔: **書く速度**がボトルネックだった
- 少し前: **判断する速度**がボトルネックになった
- 今: **統合する速度**（CI、レビュー、マージ、コンフリクト）がボトルネック

そしてこの移動は、道具を整えた分だけ進みました。並列で回せる数の上限は、注意力ではなく、**道具がどれだけ状態を持ってくれるか**で決まる。同じことが品質にも言えて、**読まなくて済む量は、壊れたときに赤くなる仕組みの量で決まります**。

レビューをやめられたのではありません。**レビューを、機械に移した**だけです。

そして今やりたいのは、**自分の判断を AI に学習させて、その AI に判断させること**です。

ボットのどの指摘を直して、どれを「意図的」と返したか。どの PR をマージして、どれを差し戻したか。その履歴は、全部 GitHub に残っています。**過去の自分の判断のログ**です。

それを学習させれば、途中の判断——いま僕がやっている分類——は僕でなくてもよくなるはずです。そして最終的には、マージまで自動で回したい。

---

## で、楽になったのかというと

ここまで自動化して、では楽になったのか。

**逆です。忙しくなりました。**

思いついたことが、その日のうちに動くようになりました。動くと触ります。触るとまた思いつきます。**アイデアの回転が上がったぶん、やることが増えました。**

減ったのは「待っている時間」と「読んでいる時間」であって、仕事そのものではなかった。

機械に仕事を奪われるはずじゃなかったのかな、と思います。

奪われたのは、たぶん仕事ではなく**言い訳**のほうでした。「時間がないからできない」が使えなくなった。空いた手にアイデアが流れ込んできて、結局また埋まっている。

---

最後に聞いてみたいのですが——**みなさんは、自分の書いた（書かせた）コードを、まだ全部読んでいますか？**

読んでいないなら、代わりに何が守ってくれていますか。読んでいるなら、いつまで読めそうですか。そこがいま、一番知りたいところです。

---

## 真似してください

冒頭にも書きましたが、この記事に出てきたものは全部、下の3つのリポジトリで**実際に動いています**。**そのままコピーすれば、同じように動くはずです。**

- [isamu/claude](https://github.com/isamu/claude) — 全プロジェクト共通の `CLAUDE.md` / `docs/` / レビュー用の `skills/`
- [receptron/MulmoTerminal](https://github.com/receptron/mulmoterminal) — `eslint.config.js` / `.github/workflows/` / リポジトリ側の `CLAUDE.md`
- [receptron/MulmoClaude](https://github.com/receptron/mulmoclaude) — `eslint.config.mjs` / `.github/workflows/`

全部いっぺんに入れる必要はありません。**効く順に並べるとこうです。**

1. **別モデルのレビューを CI に入れる**（⑥）— 一番効きます。書いた側と読む側を別のモデルにするだけ。ワークフローを1本コピーするだけで、明日から指摘が流れてきます
2. **ESLint のサイズ・複雑さ・型の締め付け**（②）— コピペで入ります。既存コードが赤くなるはずなので、**まず warn で入れて、ゼロにしてから error に上げる**（記事中の「drain してから ratchet」）
3. **ルールを pure 関数に切り出してテスト**（③）— ここだけは設計の話なので時間がかかります。でも一番寿命が長い
4. **CI を3 OS に広げる**（⑤）— 手元にない環境を持つのは、これしか方法がありません

逆に、**最初にやらなくていい**のは重複・デッドコードのスキャン（④）です。あれは量が増えてから効くもので、初日から入れても「回避の作法」を覚えるだけでした。

:::message
本文中の 📎 リンクは、**2026年7月26日時点のコミットに固定**してあります。設定は変わっていくので、最新を見たいときはリポジトリのデフォルトブランチをどうぞ。

- MulmoTerminal: [`5e82524`](https://github.com/receptron/mulmoterminal/tree/5e8252440ddb7cb5e4df94e9793935fada0d5d9a)
- MulmoClaude: [`7773cd7`](https://github.com/receptron/mulmoclaude/tree/7773cd70324c3c9e4be3e143fbe4c2bd83b7c46a)
- isamu/claude: [`273144a`](https://github.com/isamu/claude/tree/273144a8bf83ff5ea2b92d78ae908cdb2ab4b541)
:::

---

## 関連記事

AI に思い切り書かせるための11本です。どこから読んでも大丈夫ですが、この順に並んでいます。

1. [ターミナルを自作したら、1日のコミット数が500を超えて、生産性がバグった話](https://zenn.dev/singularity/articles/diy-terminal-500-commits) — 並列運用の始まり。道具そのものを作った話
2. **1日500コミットは、もう読めない ── だからコードレビューをやめた** ← **いまここ**
3. [ユーザーの困りごとは、その日のうちに直す ── 中央値1.2時間、最速9分](https://zenn.dev/singularity/articles/issue-median-one-hour) — 機械に移せなかったものは何か
4. [strict を入れても as は止まらない ── ESLint と tsconfig の「入れたつもり」を数える](https://zenn.dev/singularity/articles/what-else-was-off) — 規約に書いても、機械が止めていなければ守られない
5. [AIでがんがん書く時代の「きれいなコード」の守り方](https://zenn.dev/singularity/articles/clean-code-ci-for-ai-era) — ESLint / SonarJS / jscpd / knip を CI に置く実装編
6. [jscpd で重複コードを機械的に潰す](https://zenn.dev/singularity/articles/jscpd-dry-detection-mono) — 重複検出の詳細。全体監査と CI 差分チェックの二段構え
7. [AIに大きな仕様書を渡して一気に作らせるのは、宝くじを買うようなものです](https://zenn.dev/singularity/articles/small-teams-ai) — そもそも作る前に、どこまで決めておくのか
8. [1日500コミットを日常にするツールを作りました ── これを使えばだれでも余裕です](https://zenn.dev/singularity/articles/ever-better-pm2) — その足回りを作る道具。★43,000のOSSで実測した記録つき
9. [1日500コミットを続けたら、Macが熱で落ちるようになりました](https://zenn.dev/singularity/articles/bottleneck-descends) — 速くしたら何が壊れたか。認知から物理まで、詰まる場所が降りていく話
10. [バイブコーディングを6週間続けたら、Mac の起動が20分かかるようになった](https://zenn.dev/singularity/articles/vibe-coding-mac-boot-20min) — 壊れたのは Mac ではなかった。溜め続けた一時ファイルの話
11. [ソフトウェアファクトリーは、入れるだけで建つ ── 1日500コミットを回したハーネスを全部入りで公開](https://zenn.dev/singularity/articles/centaur-complete-guide) — ここまでの足回りを、ハーネスとして全部まとめた。入れれば同じ流れで回せる
