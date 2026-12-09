---
title: "Claude Code の skill を、プラグインをまたいで1つずつ選べるようにした ── skllz"
emoji: "🧺"
type: "tech"
topics: ["ClaudeCode", "AI", "vibecoding", "個人開発", "OSS"]
published: false
publication_name: "singularity"
---

`~/.claude/skills` に、自分で書いた skill が75個あります。

その中で出来のいいものを、[Centaur](https://zenn.dev/singularity/articles/centaur-complete-guide) というプラグインに切り出して公開しました。すると困ったことが起きます。Centaur を入れると、**同じ名前の skill が17個、二重に読み込まれる**のです。

`refactor-safely` と `centaur:refactor-safely`。`codex-cross-review` と `centaur:codex-cross-review`。

しかも中身を比べると、**17個とも違っていました。** Centaur に出すときに書き直したので、手元に残っている古いほうとは別物になっています。どちらが呼ばれるかは、そのときの Claude しだいです。

## プラグインは「全部か、なしか」

素直に考えれば、重なっている側を片方止めればいいはずです。ところが、それができません。

- Claude Code は、プラグインを**まるごと**オンかオフにすることしかできません
- skill を1つずつ止める設定（`skillOverrides`）は、プラグインの skill には効きません
- 権限の設定で `Skill(name)` を拒否すれば呼ばれなくはなりますが、一覧には残り、説明文は毎回コンテキストを食います

自分の側を消せば済む、という話でもありません。手元には Centaur に入っていない skill が58個あり、それはそれで使います。公開リポジトリの skill を1つだけ借りたいこともあります（僕の場合は anthropics/skills の `pptx`）。

欲しいのは、**いくつもの出どころから skill を1つずつ選んで、1つにまとめる**ことでした。

## 1つだけ取り出すと、壊れる

skill を1つずつ入れる道具はすでにあります（Vercel の `skills` など）。でも、プラグインの skill を1つだけ取り出すと、壊れることが多いのです。

Centaur の skill の多くは、自分のフォルダの外を参照しています。

```
${CLAUDE_PLUGIN_ROOT}/docs/codex-cli.md
${CLAUDE_PLUGIN_ROOT}/tools/ever-better/src/cli.ts
```

プラグインの中なら、これはプラグインの根元を指して解決します。skill のフォルダだけを写すと、参照先はついてきません。指示は残るのに、指示が指している説明書や道具が消えます。数えてみると、Centaur の33個のうち22個がこの形でした。

もう一つ、同じ名前の skill を2つ入れると、後から入れたほうが上書きします。何も言わずに。

## skllz

そこで作ったのが [skllz](https://github.com/receptron/skllz) です。

```bash
npx skllz add https://github.com/receptron/centaur
npx skllz add ~/my-skills
npx skllz tui        # 選ぶ
npx skllz apply      # 書き出す
```

やることは単純です。

1. 出どころを足します。git のリポジトリなら `~/.skllz` に clone し、手元のフォルダならその場で読みます
2. 出どころごと、skill ごとにオン・オフします
3. オンのものを1つのプラグインにまとめて、`~/.claude/skills/<名前>/` に書き出します

最後の書き出し先がミソです。`~/.claude/skills/` の下に `.claude-plugin/plugin.json` を持ったフォルダを置くと、Claude Code は次のセッションでそれを `<名前>@skills-dir` というプラグインとして**勝手に読み込みます**。インストールの操作は要りません。選んだ skill は全部 `<名前>:<skill>` という1つの名前空間に入ります。

そのうえで、さっきの困りごとに一つずつ答えています。

名前が重なったら、書き出しを止めます。どちらかをオフにするか、`skllz rename` で片方に別の名前を付けるまで先に進みません。黙って上書きはしません。

参照しているファイルは、一緒に写します。skill の横に `skill-deps.json` を置くか、skllz の設定に書けば、`docs/` や `tools/` のファイルを同じ位置に写します。宣言されていない参照は、書き出す前に警告します。

本家にはついていきます。`skllz update` で pull して、増えた・消えた・変わった skill を報告します。新しく増えた skill は最初オフです。写すのはシンボリックリンクではなくコピーなので、本家でフォルダの構成が変わっても、入っているものが黙って変わることはありません。

## 自分の環境を整理した

ここからは、今日実際にやった整理の記録です。方針はこうでした。

- Centaur にあるものは Centaur 版を使う
- Centaur にないものは、手元の skill から取り込む
- ただし、**手元の skill には公開と非公開がある**

最後の一つが、思ったより大事でした。

### 公開と非公開

`~/.claude/skills` は、dotfiles のリポジトリ（公開）へのシンボリックリンクです。中の75個のうち、git に登録しているのが25個で、これは公開してよいもの。残りの50個は登録していない、非公開のものです。

ここで落とし穴があります。skllz の書き出し先の既定は `~/.claude/skills/<名前>/` です。リンクのままだと、**書き出したプラグインが公開リポジトリの中にできてしまいます。** 中には非公開の skill も入ります。うっかり `git add` すれば公開です。

（skllz 自身も、書き出し先が git の作業ツリーの中だと警告を出します。今回はそれに救われました。）

そこで、置き場所をこう分けました。

```
~/dotfiles/skills/             公開。git 管理。skllz は読むだけ
~/private-skills/              非公開。git に未登録だった skill を写した
~/.skllz/                      skllz の設定と、clone した Centaur など

~/.claude/skills/              リンクをやめて、ただのフォルダに
  mine/                        skllz が書き出すプラグイン（mine@skills-dir）
```

### 出どころは4つ

| 出どころ | 場所 | オン |
|---|---|---|
| centaur | receptron/centaur（clone） | 33 / 33 |
| public | dotfiles の skill フォルダ | 11 / 74 |
| private | 非公開フォルダ | 46 / 49 |
| anthropic | anthropics/skills（clone） | 1 / 19（`pptx` だけ） |

`public` の出どころは dotfiles のフォルダをそのまま読むので、非公開の skill も一緒に見えます。それは全部オフにして、Centaur と重なる14個もオフにしました。残ったのが、公開していて Centaur にない11個です。

`skllz tui` で開くと、こう見えます。

```
skllz  plugin mine  ·  91 skill(s) on
↑↓ move  →← open/close  space on/off  s save  a apply  q quit  ^C quit unsaved
▸ ◐ anthropic  1/19 on
▸ ● centaur  33/33 on
▸ ◐ private  46/49 on
▾ ◐ public  11/74 on
    ● adopt-from-sibling
    ○ agents-sdk
    ● auto-drive
    ○ basin
    ○ cf-cli
    ○ ci-fix
    ○ ci-parity
```

`●` がオン、`○` がオフ、`◐` が一部だけオンです。space で切り替えて、`a` を押すと、書き出す前に「何を書くか」が出ます。そこで `y` を押したときだけ書き込みます。

### 参照ファイルを写す

Centaur の22個が参照しているファイルは、`skllz deps suggest` で skill ごとに洗い出して、skllz の設定に書きました。`tools/ever-better/` のようにフォルダごと要るものは、フォルダ単位で指定します。

書き出してみると、こうなりました。

```
$ npx skllz apply
wrote 91 skill(s) and 149 file(s) to /Users/you/.claude/skills/mine
Claude Code loads it in the next session as mine@skills-dir
```

### 切り替え

最後に、`~/.claude/skills` のリンクを外して、ただのフォルダに差し替えました。

```bash
mv ~/.claude/skills ~/.claude/skills.link-backup   # リンクの名前を変えるだけ
mkdir ~/.claude/skills
npx skllz apply
```

元に戻したくなったら、リンクを戻すだけです。dotfiles の中身には一切触っていません。

Centaur と重なっていた ever-better 系の skill は、別のプラグインとしても入れていました。そちらは `npx skllz plugins off ever-better@ever-better` で止めました。

## 結果

Claude Code を再起動すると、skill の一覧に `mine:refactor-safely`、`mine:cloudflare`、`mine:pptx` ……と並びました。

`/refactor` と打つと、候補は1つだけです。

```
/mine:refactor-safely (refactor-safely)   (mine) Refactor code without changing behaviour by accident …
```

二重読み込みは消えました。括弧の中にあるとおり、前に `mine:` を付けない名前でもメニューから見つかります。

一つだけ、一覧に出てこない skill がありました。Centaur の `setup` です。これは `SKILL.md` に `disable-model-invocation: true` と書いてある skill で、人が `/mine:setup` と打ったときだけ動きます。Claude が自分の判断で呼ぶ一覧には、もともと出ない種類です。

## 作りながら使う

いちばん手を焼いているのは、実はここです。

僕は skill を作りながら、同じ skill を毎日使っています。Centaur の skill は Centaur のリポジトリで直し、手元にしかない skill は dotfiles で直します。直したものを、別のセッションですぐに使います。作る場所と使う場所が同じだと、この二つが混ざります。

冒頭の17個のずれが、まさにそれでした。Centaur に移してからは Centaur の側で直していたのに、毎日読み込まれていたのは手元に残った古いほうです。直したつもりの skill を、直す前の版で使い続けていたことになります。

逆向きもありました。今回の整理の途中で、dotfiles 側の `skill-gepa` に書きかけの変更が残っているのに気づきました。作業途中のものが、そのまま毎日の作業に読み込まれていたわけです。

skllz を入れてからは、どの版を使うかを出どころで決めています。

普段使いの Centaur は、GitHub から clone したものです。手元の作業コピーで直している途中の変更は、push して `skllz update` と `skllz apply` を通るまで使われません。「使う」のは公開した版だけ、ということです。

書きかけをすぐに試したいときは、作業コピーのフォルダも出どころとして足せます。同じ名前がぶつかると書き出しが止まるので、`skllz rename` で試す側に別の名前（たとえば `refactor-safely-dev`）を付ければ、新旧を並べて使い比べられます。

もう一つ気をつけているのは、書き出した `~/.claude/skills/mine/` の中を直さないことです。中身はコピーなので、そこを直しても出どころには戻りませんし、次の `apply` で置き換わります。直すのは、いつも出どころの側です。

## 使ってみる

Node 24 以上と git があれば動きます。

```bash
npx skllz add https://github.com/receptron/centaur
npx skllz tui
```

`tui` で選んで、`a` で中身を確かめて、`y` で書き出します。次のセッションから使えます。何かあれば [issue](https://github.com/receptron/skllz/issues) にどうぞ。

## 関連記事

- [ソフトウェアファクトリーは、入れるだけで建つ ── 1日500コミットを回したハーネスを全部入りで公開](https://zenn.dev/singularity/articles/centaur-complete-guide) — 今回の整理で中心にした Centaur の全体像
