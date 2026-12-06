---
title: "CLAUDE.md と AGENTS.md の最新の書き方 ── 論文7本と Anthropic・OpenAI の公式文書から読む"
emoji: "📝"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["ClaudeCode", "Codex", "AIエージェント", "LLM", "プロンプト"]
published: false
publication_name: "singularity"
---

CLAUDE.md や AGENTS.md の書き方は、この1年で大きく変わりました。少し前までは「プロジェクトの構成を詳しく書く」「守ってほしい行は IMPORTANT で強調する」が定番でしたが、今の公式文書はどちらも「やらなくてよい」側に入れています。指示ファイルが本当に効いているのかを測った論文も、2026年に入って相次いで出ました。

この記事では、今の時点で何が分かっていて、公式が何を勧めているのかを整理します。読むのは次の資料だけです。ブログやまとめ記事は根拠に使いません。

**論文（arXiv）**

- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988)（ETH Zurich ほか。v1 は 2026年2月、本記事は 2026年9月の v3 を読む）── 指示ファイルを置くと、コーディングエージェントの成績が上がるのかを測った研究
- [Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories](https://arxiv.org/abs/2607.27250)（2026年7月）── Claude Code と Codex の二つで、指示ファイルの入れ方を変えて比べた研究
- [Agent READMEs: An Empirical Study of Context Files for Agentic Coding](https://arxiv.org/abs/2511.12884)（2025年11月）── 公開リポジトリにある指示ファイルの中身を大量に集めて分類した研究
- [Does the Agent's Map Match the Territory?](https://arxiv.org/abs/2611.29916)（2026年11月）── 指示ファイルに書かれた構成や依存の規則が、実際のコードと合っているかを調べた研究
- [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538)（2025年7月）── 指示の数を増やしていくと、どこまで守られるかを測った研究
- [Can Large Language Models Truly Understand Prompts? A Case Study with Negated Prompts](https://arxiv.org/abs/2209.12711)（2022年9月）── 否定形のプロンプトにモデルがどう反応するかを測った研究
- [Suppressing Pink Elephants with Direct Principle Feedback](https://arxiv.org/abs/2402.07896)（2024年2月）──「ある話題を避けて」と頼んだときの振る舞いを扱った研究

**公式文書**

- Anthropic: [How Claude remembers your project](https://code.claude.com/docs/en/memory) ── Claude Code の CLAUDE.md の仕様と書き方
- Anthropic: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) ── Claude Code の使い方の公式指針
- Anthropic: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) ── Claude 向けプロンプトの書き方
- Anthropic: [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025年9月）── エージェントに渡す文脈の設計についての技術記事
- OpenAI: [Codex best practices](https://learn.chatgpt.com/guides/best-practices) ── Codex と AGENTS.md の使い方
- OpenAI: [GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide) ── GPT-5 向けプロンプトの書き方

公式文書は随時更新されるので、本記事の引用は 2026年12月7日に読んだ版のものです。1〜4章は資料に書いてあることだけを書き、5章で今の書き方を一覧にまとめます。筆者の解釈は最後の6章に分けます。

先に結論を書くと、今の書き方は次の一文に集約されます。**モデルがコードを読んでも分からないことだけを、短く、強調せず、理由を添えて書く。例外を許さない規則は文章ではなく設定で強制する。**

## 1. 論文：指示ファイルは成績を上げるのか

### 置いても成功率はほとんど上がらず、コストは2割増える

最も直接的なのが「Evaluating AGENTS.md」です。SWE-bench の課題と、開発者が書いた指示ファイルを実際に持つリポジトリから集めた課題の二つで、指示ファイルあり・なしを比べています。

要旨の結論は「指示ファイルは全体として成功率を上げない一方、推論コストを平均20%以上増やす」です。v3 の本文にある数字を拾うと、次のようになります。

| 条件 | 成功率の変化 | コスト |
|---|---|---|
| LLM が生成した指示ファイル | SWE-bench で約0.5ポイント減、もう一方で約2ポイント減（どちらも有意差なし） | 約20%増、約23%増 |
| 開発者が書いた指示ファイル | 平均2.4ポイント増（有意差なし） | 最大19%増 |

成功率が上がらない理由は「無視されるから」ではありません。逆で、**書いたことはよく守られます**。たとえば `uv` に言及したファイルがあると、エージェントは課題1件あたり平均1.6回 `uv` を使い、言及がないとほぼ使いません。テストの実行回数や、検索・読み込みの回数、推論トークンも増えます。守った分だけ手数が増え、それが成功に結びついていない、という結果です。

内容別では、**リポジトリの概要説明は役に立たない**と書かれています。概要があっても、関係するファイルにたどり着く速さは変わりませんでした。

面白いのは、リポジトリから既存のドキュメントを全部消した条件です。この条件では LLM が生成した指示ファイルが平均2.7ポイント成績を上げ、開発者が書いたものを上回りました。著者らは「生成されたファイルは既存のドキュメントの繰り返しが中心なので、他に資料がないときだけ価値が出る」と解釈しています。

著者らの勧めは二つです。LLM による自動生成は今のところ使わない。人が書く場合は、README に無く、エージェントに必要な指示だけ（独自の慣習や、性能・安全などの要件）を書く。そして、成績を上げるための工夫は導入前に厳密に評価すべきだ、としています。

なお v1 の要旨は「生成されたファイルは成績を下げ、開発者が書いたものはわずかに上げる」というもう少し差のある書き方でした。引用するときは版に注意が必要です。

### 別のエージェントで測っても、正答率は動かない

「Do Context Files Help Coding Agents?」は、Claude Code と Codex の二つで、指示ファイルを入れない・毎回全部入れる・必要な部分だけ取り出す、を比べています。288回の実行で、結論は「文脈の入れ方は、どちらのエージェントでも正答率を測れるほどには動かさない」でした。

失敗の中身を分類すると、原因は知識の不足ではなく、機能の設計、パターンの選び方、正確な配線といった実装の力の不足でした。実際の AGENTS.md を入れても、惜しい失敗が成功に変わった例は一つもなかったと書かれています。

規模は3リポジトリの17課題と小さく、効果の大きさは「おおむね10〜15ポイント以内」と幅を持って示されています。「効果がゼロ」と言える研究ではなく、「大きな効果は無い」と言える研究です。

### 実際の指示ファイルには何が書かれているか

「Agent READMEs」は、1,925リポジトリから2,303個の指示ファイルを集めて中身を分類しました。

- 多いのはテスト手順（75.9%）、実装の詳細（70.8%）、構成の説明（68.1%）
- 安全（14.8%）や性能（14.5%）に触れたものは少ない
- 一度書いて終わりではなく、小さな追記を重ねて育つ。文書というより設定ファイルに近い

「Evaluating AGENTS.md」が「役に立たない」とした構成の説明が、実際には最もよく書かれている項目の一つだということになります。

### 書いてある規則は、コードと合っているか

「Does the Agent's Map Match the Territory?」は、3,602個の指示ファイルから、確かめられる記述だけを抜き出して実際のコードと照合しました。

- パスの記述（4万件余り）のうち、本当に間違っていたのは推定2.2%。README と同程度
- コードが動いて古くなった記述の61%は直されていて、多くは同じコミットで直っていた
- 「どこからどこを import してよいか」という依存の規則は、184件中33件（18%）が**書いた当日から**コードと合っていなかった。ほぼすべてが直されないまま残っていた

著者らのまとめは「指示ファイルは構成の地図としてはおおむね信頼できるが、規則集としては信頼しにくい。規則が実際の構成ではなく、こうありたいという構成を書いていることが多いから」です。

### 指示の数が増えると守られなくなる

「How Many Instructions Can LLMs Follow at Once?」は、指示を最大500個まで増やしながら、どれだけ守られるかを20個のモデルで測りました。最上位のモデルでも500個では正答率68%にとどまり、**前の方にある指示ほど優先される**偏りも見つかっています。課題はビジネス文書にキーワードを含めるもので、コーディングではありません。それでも「指示を足すほど一つ一つが薄まる」ことの一つの裏付けにはなります。

## 2. Anthropic の公式文書に書いてあること

### 長さ：200行未満、関係する場面でだけ読み込む

[CLAUDE.md の説明](https://code.claude.com/docs/en/memory)には、はっきり目安があります。

> target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence.

1ファイル200行未満を目安にする。長いと文脈を食い、守られにくくなる、という説明です。続けて、`@path` で別ファイルを読み込ませる書き方は整理には役立つが、一緒に読み込まれるので量は減らない、と注意しています。一部のファイルにしか関係しない規則は、`paths` で対象を絞った `.claude/rules/` に移します。毎回は要らない手順はスキルに移します。

### 中身：コードを読んでも分からないことだけ

[Claude Code のベストプラクティス](https://code.claude.com/docs/en/best-practices)の「Keep CLAUDE.md short」の節には、残すべきものが四つ挙がっています。

- 作業を確かめる方法：テスト、型チェック、リントの正確なコマンドと、テストを1ファイルだけ流す方法
- コードが紛らわしい箇所：あちこちにあるが新しいコードでは真似してはいけない古いパターンや、使われていないように見えて実は使われているディレクトリ
- リポジトリに書かれていない決定：チームが決めたエラー処理の関数、デプロイの方法、移行作業の確認が必要なもの
- すでに2回直したこと

同じ文書の「もうやらなくてよいこと」の表には、こう書かれています。

> Describe your architecture and file layout in `CLAUDE.md` — Claude reads the repo itself. Only write down what isn't in there.

構成やファイル配置の説明は要らない、Claude は自分でリポジトリを読む、という指針です。1章の「概要説明は役に立たない」という測定結果と同じ方向を向いています。

### 強調：IMPORTANT や大文字は「古い助言」

同じ表に、強調についての項目があります。

> Add IMPORTANT or ALL CAPS to instructions Claude keeps missing — Older models sometimes needed the emphasis. Current ones follow a plainly worded line, and piling on emphasis mostly makes Claude over-apply the rule.

昔のモデルには強調が必要なこともあったが、今のモデルは普通に書いた一文に従う。強調を重ねると、規則を必要以上に当てはめる方向に働く、という説明です。守られない行があるときの見立ても書かれています。ファイルが長すぎてその行が埋もれているか、例外を許さない規則なのでフックや拒否ルールに移すべきか、のどちらかです。

[プロンプトの書き方の指針](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)にも同じ趣旨があります。Claude Opus 4.5 と 4.6 は以前のモデルよりシステムプロンプトによく反応するので、道具を使わせるために書いた強い言い方が、今度は使いすぎを招く。「CRITICAL: You MUST use this tool when...」は「Use this tool when...」程度に和らげる、とされています。

### 強制：例外を許さない規則は、文章の外に出す

ベストプラクティスの文書は、指示の効き方を二つに分けています。CLAUDE.md、プロンプト、スキルは、モデルが読んで判断するもので、守る保証はない。フック、拒否ルール、管理設定は、Claude Code（実行環境）が毎回必ず適用する。

> If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply.

例として「.env を読まない」「編集後に必ずフォーマッタを流す」「migrations フォルダを触らない」が挙がり、「ほとんど守られるが、"ほとんど" では困るものは設定に移す」と書かれています。一方で、強制するものは少なく保つべきだとも書かれています。「名前付き export を好む」のように例外がある好みは CLAUDE.md に残す。フックや拒否ルールが40個もあるなら、ほとんどは Claude に任せてよい好みだろう、という書き方です。

### 矛盾：どちらが選ばれるかは不定

CLAUDE.md の説明には、矛盾についての注意もあります。

> if two instructions contradict each other, Claude may pick one arbitrarily.

二つの指示が矛盾すると、どちらかが任意に選ばれる。対策として、入れ子の CLAUDE.md や `.claude/rules/` を含めて定期的に見直すこと、`/doctor prompt-audit` で古い指示や矛盾を洗い出せることが書かれています。

また、CLAUDE.md の中身はシステムプロンプトではなく、その後に来るユーザーメッセージとして渡される、と明記されています。曖昧な指示や矛盾した指示は特に、厳密に守られる保証はない、という位置づけです。

### 文脈の設計：「ちょうどよい高さ」で書く

[文脈設計の記事](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)は、プロンプトを書くときの二つの失敗を挙げています。一つは、望む振る舞いを正確に引き出そうとして、壊れやすい分岐をプロンプトに書き込むこと。もう一つは、具体的な手がかりのない漠然とした方針しか書かないこと。その間の「ちょうどよい高さ」を狙え、というのがこの記事の主張です。

目指すのは「望む結果の確率を最大にする、できるだけ小さく情報の濃いトークンの集まり」です。例外のケースを大量に列挙することについては、はっきり「勧めない」と書かれています。

## 3. OpenAI の公式文書に書いてあること

### 短く正確に、同じ失敗が2回起きたら足す

[Codex のベストプラクティス](https://learn.chatgpt.com/guides/best-practices)の AGENTS.md の節は、Anthropic とほぼ同じことを言っています。

> A short, accurate `AGENTS.md` is more useful than a long file full of vague rules.

短く正確な AGENTS.md の方が、曖昧な規則だらけの長いファイルより役に立つ、という一文です。足し方についても書かれています。基本から始め、同じ失敗が繰り返されたときだけ規則を足す。Codex が同じ失敗を2回したら、振り返らせて AGENTS.md を更新する。ファイルが大きくなったら、本体は短く保ち、計画やレビュー用の別ファイルを参照させる。

入れるべき項目としては、リポジトリの構成、実行方法、ビルド・テスト・リントのコマンド、開発の慣習と PR への期待、**制約と「してはいけないこと」**、そして「完了とは何か、どう確かめるか」が挙がっています。

### 矛盾と強い言い方は、GPT-5 に特に効く

[GPT-5 のプロンプトガイド](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide)には、矛盾についてかなり強い書き方があります。矛盾したり曖昧だったりする指示は、他のモデルより GPT-5 に大きな害を与える。モデルが矛盾を解消する道を探して推論を浪費するからだ、という説明です。

強い言い方については、Cursor の例が紹介されています。Cursor は以前「Be THOROUGH when gathering information. Make sure you have the FULL picture before replying.」というプロンプトを使っていました。古いモデルではうまく働いていましたが、GPT-5 では逆効果で、小さな作業でも検索を何度も繰り返すようになりました。言い方を和らげると、自分の知識で足りるときと道具を使うべきときを、よりうまく選ぶようになったと書かれています。

## 4. 言い回し：理由を添え、望む形を書く

2章と3章で、強調は和らげるべきだと分かりました。一文の書き方については、ほかに二つの推奨があります。

### 理由を添える

Anthropic のプロンプト指針には、理由を添えることの効果が例つきで書かれています。

> **Less effective:** NEVER use ellipses
>
> **More effective:** Your response will be read aloud by a text-to-speech engine, so never use ellipses since the text-to-speech engine will not know how to pronounce them.

読み上げエンジンが発音できないから省略記号を使わない、と理由を添えた方が効く。「Claude は説明から一般化できる」と書かれています。理由があれば、規則に書かれていない似た場面にも当てはめられる、ということです。

### 望む形を書く（否定形が禁止なわけではない）

同じ指針の書式の節には「Tell Claude what to do instead of what not to do」とあります。例は「マークダウンを使わないで」の代わりに「流れるような段落で書いて」と言え、というものです。

これが「否定形で書くな」と広まっていることがありますが、資料の範囲ではそこまでは言えません。上のよい例も「never use ellipses」と否定形のままで、改善点は理由を足したことです。Claude Code のベストプラクティスにある CLAUDE.md の手本にも、否定形の行があります。

```markdown
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code
```

OpenAI の Codex の文書も「制約と、してはいけないこと」を入れるべき項目に挙げています。

否定形の弱さを示す論文としては、大きいモデルほど否定形のプロンプトで成績が落ちたという [Jang らの研究](https://arxiv.org/abs/2209.12711)（2022年）がありますが、対象は OPT、GPT-3、InstructGPT で、今のモデルより何世代も前です。[Pink Elephants の論文](https://arxiv.org/abs/2402.07896)（2024年）は、ある話題を避けるよう頼んでも言及が減らない現象を出発点にしていますが、会話での話題の回避を扱っており、コーディングエージェントへの規則とは別の問題です。今のモデルで否定形と肯定形の規則を直接比べた一次研究は、今回の調査では見つかりませんでした。

## 5. 今の書き方の一覧

1〜4章の内容を、書き方の項目ごとにまとめます。

| 項目 | 今の推奨 | 根拠 |
|---|---|---|
| 長さ | 1ファイル200行未満。短く正確に | Anthropic と OpenAI の両方に明記。指示が増えると守られにくくなる測定もある |
| 書く内容 | 検証のコマンド、紛らわしい箇所、リポジトリの外で決まったこと、2回直したこと | Anthropic に明記。OpenAI も「同じ失敗が2回起きたら足す」 |
| 書かない内容 | 構成やファイル配置の説明、一般論 | Anthropic に明記。「Evaluating AGENTS.md」でも概要説明は役に立たなかった |
| 自動生成 | そのまま使わず、叩き台として削る | 「Evaluating AGENTS.md」で生成ファイルはコストだけ増えた。OpenAI も「編集して使う」 |
| 分け方 | 一部にだけ関係する規則は `paths` 付きの規則ファイルやスキル、作業ごとの別ファイルへ。`@import` では量は減らない | Anthropic と OpenAI の両方に明記 |
| 強調 | IMPORTANT、MUST、大文字、「徹底的に」を使わず、普通の文で書く | Anthropic と OpenAI の両方に明記。強調は当てはめすぎを招く |
| 理由 | 規則に「なぜか」を添える | Anthropic に明記 |
| 言い回し | 書式のように望む形が書けるものは、望む形で書く。避けるものが具体的な否定形は使ってよい | Anthropic に明記。両社の手本や推奨項目に否定形の規則がある |
| 強制 | 例外を許さない規則はフック、拒否ルール、管理設定へ。強制は少なく保つ | Anthropic に明記 |
| 点検 | 矛盾と、コードと合わなくなった規則を定期的に取り除く | Anthropic と OpenAI の両方に明記。依存の規則の18%が書いた当日から外れていたという測定もある |

## 6. 筆者の整理：運用の手順

ここからは、上の資料を踏まえた筆者の解釈です。5章の項目を、実際に書いて育てる順番に並べ直すと次のようになります。

1. **最初は `/init` の出力を叩き台にして、削る。** 構成の説明や一般論を消し、検証のコマンドと、コードから読み取れない決定だけを残します
2. **同じことを2回直したら、一行足す。** そのとき、強調語ではなく理由を添えます
3. **守られない行が出たら、まず長さを疑う。** 一部にしか関係しない規則を `paths` 付きの規則ファイルやスキルに移して、本体を短くします
4. **それでも守られず、例外を許さない規則なら、フックや `permissions.deny` に移す。** 文章に残すのは、モデルが判断してよい好みだけにします
5. **ときどき全体を点検する。** 矛盾した行、古くなった行、モデルの世代が変わって不要になった強調を取り除きます

1章の論文が示すとおり、指示ファイルを工夫しても成功率が大きく上がるとは期待できません。指示ファイルの役目は、成績を上げることより、モデルが知りようのない事実を伝えることと、余計な手数を増やさないことにある、と読むのが資料に一番沿った理解だと思います。
