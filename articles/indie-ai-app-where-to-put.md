---
title: "個人開発のAIアプリ、どこに置くか——クラウドに出す前に、課金・トークン・セキュリティを公式資料で整理する"
emoji: "🏠"
type: "tech"
topics: ["個人開発", "AI", "vibecoding", "セキュリティ", "ClaudeCode"]
published: true
publication_name: "singularity"
---

## 結論

AI アプリができた。次はクラウドにデプロイしてサービスにしよう。**その前に、一度止まってください。**

- **多くの人に使ってもらい、課金して大きくしたい** → クラウド
- **作ったものを使ってもらいたいだけ** → 手元で動くツールとして配る

個人開発の多くは、後者で足りると思っています。後者なら、個人開発の AI アプリで重い3つの課題（AI の利用料、課金、セキュリティ）が、**ほとんど消えるか、ぐっと軽くなる**からです。

| | クラウドのサービス | 手元で動くツール | iOS アプリ + 端末内の AI |
|---|---|---|---|
| **向いている目的** | 事業として大きくする | 使ってもらう | スマホで軽い AI 機能を使ってもらう |
| **課金** | 必要。決済、解約、返金まで作る | 考えなくてよい | 無料で配るなら不要 |
| **トークン** | 原則、自分が払う | ユーザーが用意する | かからない |
| **セキュリティ** | 全員分のデータを自分が守る | 守る範囲が狭い。ゼロではない | 端末内で完結すれば狭い |
| **ソース公開** | 慎重に判断 | 真似されてよいなら公開。**利点もある** | どちらでも |

迷ったら、**手元で動くツールから始める**のがおすすめです。

以下、この表の理由です。AI の契約まわりは思い込みで書くと危ないので、Anthropic / OpenAI / Apple / Stripe / Electron の公式資料で確認しました（2026年12月18日時点）。どこに置くかの判断は、筆者の意見です。

:::message
「誰に見せるか」で置き場所を決める話は、前の記事 [vibe coding で、安易にクラウドを使うな](https://zenn.dev/singularity/articles/vibe-coding-deploy-and-security) に書きました。今回はその続きで、**個人開発の AI アプリ**に絞ります。
:::

## クラウドに置くと、3つの課題がつながる

AI アプリが普通の Web アプリと違うのは、**使われるたびに、お金が出ていく**ことです。

1. サーバーから AI を呼ぶので、**トークン代は自分に請求される**
2. 払いきれないので、**課金が必要になる**
3. 課金するとユーザー管理が要り、**預かるデータと守る責任が増える**

1つ目を引き受けた時点で、残りの2つもついてきます。

課金は、決済ボタンを置けば終わりではありません。[Stripe の公式資料](https://docs.stripe.com/billing/subscriptions/webhooks)では、サブスクの処理のほとんどは非同期なので、通知を受け取る送信先が必要だと説明しています。支払いの失敗、解約後の利用停止、返金、不審請求にも対応します。**アプリ本体とは別に、もう1つ作るものがある**と考えてください。

セキュリティも、AI ならではの心配が増えます。API キーが漏れたり、使い放題の入口が見つかったりすると、**情報だけでなくお金も出ていきます**。

## 手元で動くツールにすると、何が消えるか

作り方は何でもかまいません。

- Rust などで書いた、単体で動くアプリやコマンド
- Electron のデスクトップアプリ
- Python + HTML や、Node.js + React / Vue を手元で起動して、ブラウザで開く形

どれも、**自分のサーバーを持たない**のが共通点です。

- **課金**: 自分に請求が来ないので、回収しなくてよい
- **トークン**: ユーザーが、自分の契約や API キーで払う
- **セキュリティ**: 他人のデータを預からない。自分のところから全員分が漏れる、という事故が起きない

失うものもあります。インストールの手間がかかり、スマホからは使いにくく、複数人でのデータ共有も苦手です。それでも、最初の数十人に使ってもらうには十分だと思います。

### ユーザーの月額契約は使えるのか

AI のアプリを使いたい人は、たぶんもう Claude や ChatGPT に月額を払っています。それをそのまま使えれば、ユーザーの追加負担はありません。

ただし、**「使えるかどうか」は会社ごとに条件が違います**。ここは必ず確認してください。

| | 自作アプリから月額契約を使う | 確実な方法 |
|---|---|---|
| **ChatGPT** | オープンソースと、手元で動く個人プロジェクトは可。有料アプリや、遠隔のサーバーで動くアプリは申し込みが必要 | API キー |
| **Claude** | 自作アプリに Claude.ai のログインを組み込むのは、事前の承認がなければ不可 | API キー |

**ChatGPT** には、公式の仕組みがあります。「Sign in with ChatGPT」です。[OpenAI の解説](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt)は、対象をこう書いています。

> available for open-source tools and personal projects that run locally
> （オープンソースのツールと、手元で動く個人プロジェクトで利用できる）

対象プランのユーザーは、API キーを作らずに、自分のプランの枠でアプリの AI 機能を使えます。

**Claude** は違います。[Claude Code の公式資料](https://code.claude.com/docs/en/legal-and-compliance)は、製品やサービスを作る開発者に API キーを使うよう求め、次のことを認めていません。

- 自作アプリに Claude.ai のログインを組み込むこと
- ユーザーに代わって、Pro や Max などの契約の認証情報でリクエストを流すこと
- Claude.ai の認証情報を集めたり、保存したり、仲介したりすること

一方で同じ資料は、**ユーザー本人が、改変していない Claude Code に自分の契約でサインインすること**は妨げない、とも書いています。手元の Claude Code に作業を頼む形のツールなら、この範囲に収まる余地があります。ただし、どこまでがよいかを筆者が保証することはできません。配る前に最新の規約を読み、迷ったら問い合わせてください。

:::message alert
この条件は変わります。実際、Claude の契約での Agent SDK の扱いは、2026年に[変更が発表され、その後に保留](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)されました。**月額契約だけに頼らず、API キーでも動くようにしておく**と安全です。
:::

### セキュリティは「ほぼ大丈夫」だが、3つだけ見る

守る範囲は狭くなりますが、ゼロにはなりません。

1. **自分の API キーを入れて配らない。** 配ったアプリの中身は、取り出せるものと考えます。キーはユーザーに入れてもらい、OS の資格情報の保管場所（macOS ならキーチェーン）に置きます
2. **ブラウザで開く形なら、`localhost` だけで待ち受ける。** `0.0.0.0` にすると、同じネットワークの他の人から見えることがあります
3. **外から来た内容を、そのまま実行しない。** 手元のアプリは、その PC のファイルに手が届きます。[Electron の公式資料](https://www.electronjs.org/docs/latest/tutorial/security)も、ファイルやシェルに触れられること、信頼できない内容を表示するのは重大な危険であることを警告しています。AI にファイル操作やコマンド実行をさせるなら、**実行前に確認を挟んでください**

もう1つ。手元で動いても、**AI に送った内容は AI の会社に届きます**。「データは外に出ません」とは書かないでください。

## ソースは公開するか

**真似されてもよいなら、公開をおすすめします。**

- 手元で動かすアプリは、「中で何をしているのか」が気になるものです。公開すれば、使う人が確かめられます
- 前の節のとおり、**ChatGPT の契約を使える対象に、オープンソースがはっきり入っています**。公開が、トークンの問題を解く手段にもなります

公開する前に、履歴も含めて API キーが入っていないかだけは確認してください。

逆に、真似されたら困るものが事業の中心にあるなら、公開しません。それは、次のクラウドを考える段階に来ている、ということでもあります。

## それでもクラウドを選ぶとき

会社にして、営利で大きくしていきたい。**誰でも、簡単に、しかも多くの人は無料で使える**ものにしたい。それなら、クラウドのサービスを考えるべきです。インストールも API キーも求めずに使い始めてもらうには、手元で動くツールでは限界があります。

ただし、無料で使う人の分も、トークン代は自分が払います。公開する前に、次の4つを決めてください。

1. **1人が1日に使える上限。** 無料の枠は、特に小さく始める
2. **全体の上限。** 月にいくらを超えたら止めるか
3. **収支。** 有料の1人が、無料の何人分を支えるのか
4. **データの守り方。** 具体的な方法は[前の記事](https://zenn.dev/singularity/articles/vibe-coding-deploy-and-security)へ

この4つに答えが出ないなら、まだ手元で動くツールのままでよいと思います。**欲しがる人がいるとわかってから、クラウドに上げても遅くありません。**

## 番外：iOS アプリで、端末内の AI を使う

筆者はまだ試していませんが、もう1つ面白い道があります。

Apple の Foundation Models フレームワークを使うと、iPhone に入っている AI をアプリから呼び出せます。[Apple の解説](https://developer.apple.com/videos/play/wwdc2025/286/)によれば、処理は端末内で行われ、オフラインでも動き、アプリの容量も増えません。**トークン代も、API キーも要りません。**

大きいモデルが必要なら、Apple のサーバー側のモデルもあります。[App Store Small Business Program の参加者で、初回ダウンロードが200万件未満](https://developer.apple.com/private-cloud-compute/)などの条件を満たせば、クラウド API の費用はかかりません。1日あたりの利用上限はあります。

気をつける点は3つです。

- 使えるのは [Apple Intelligence の対応機種](https://support.apple.com/ja-jp/121115)だけ（iPhone なら 15 Pro 以降の対応モデル）
- 端末内のモデルは小さいので、要約や分類のような軽い仕事から試す
- アプリ内の機能を有料にするなら、[原則として App 内課金](https://developer.apple.com/app-store/review/guidelines/)を使う

## まとめ

> **使ってもらいたいだけなら、手元で動くツール。**
>
> **事業として大きくしたいなら、クラウド。**

作ったらデプロイする、は当たり前の手順に見えます。でも AI アプリでは、その一手で**トークン代と課金とセキュリティをまとめて引き受ける**ことになります。

引き受ける理由ができてからで、間に合います。

## 参考（一次情報）

- [Legal and compliance（Claude Code）](https://code.claude.com/docs/en/legal-and-compliance) — 月額契約の認証情報と、開発者が使うべき認証方法
- [Agent SDK overview（Claude Code）](https://code.claude.com/docs/en/agent-sdk/overview) — 事前の承認なしに Claude.ai のログインを提供できない旨の記載
- [Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) — 変更の保留と、現在の扱い
- [Integrating Sign in with ChatGPT in your open-source app](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt) — 対象になるアプリの条件
- [Using your ChatGPT plan in other apps and sites](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) — ユーザー側から見た対象プランと上限
- [サブスクリプションで Webhook を使用する（Stripe）](https://docs.stripe.com/billing/subscriptions/webhooks) — 支払い失敗、解約、返金の扱い
- [Security（Electron）](https://www.electronjs.org/docs/latest/tutorial/security)
- [Meet the Foundation Models framework（Apple）](https://developer.apple.com/videos/play/wwdc2025/286/)
- [Private Cloud Compute（Apple）](https://developer.apple.com/private-cloud-compute/) — 無料で使える条件と上限
- [App Review Guidelines（Apple）](https://developer.apple.com/app-store/review/guidelines/) — 3.1.1 App 内課金
