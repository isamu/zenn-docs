---
title: "無料で役立つセキュリティ学習サイト【IPA・OWASPから動画・AI・ツールまで】"
emoji: "🛡️"
type: "tech"
topics: ["security", "owasp", "ipa", "cybersecurity", "ctf"]
published: true
publication_name: "singularity"
---

無料で使えるセキュリティの学習サイト・情報源を、目的別にまとめました。各サイトについて「誰向けか」「どう役立つか」を1〜2行で添えています。

この記事について:

- 載せたのは、公的機関・標準化団体・オープンソース団体・セキュリティ企業・専門家本人など、**運営元がはっきりしているサイトだけ**です。まとめサイトや転載、特定の製品・言語だけに向けた個別の資料は入れていません
- すべて無料で使えます。一部のサービスは有料プランもありますが、無料の範囲で役立つものを選んでいます
- すべてのリンクは、2026年12月に実際にアクセスし、ページの題名や中身がサイト名と一致することを確認しています。確認しきれなかったサイトは載せていません（ボット対策でページが開けなかった一部のニュースサイトは、そのサイトの RSS で確認しました）
- 日本語か英語で読めるサイトに絞っています
- 説明は各サイトが自分で掲げている目的に沿って書いています。おすすめ度のような主観的な評価は付けていません

どこから見ればよいか:

| あなたが | まず見る章 |
|---|---|
| セキュリティに詳しくない | 3. 一般の人も楽しめる、4. 動画で学ぶ |
| 初めて学ぶ | 1・2. 公式な基礎、4. 動画で学ぶ |
| Web やアプリを作るエンジニア | 5. エンジニア向けガイド、6. 学習・演習 |
| 手を動かして試したい | 6. 学習・演習、7. ツール |
| AI を使う・作る | 8. AI 時代のセキュリティ |
| 社内のルールや体制を作る | 9. 企画・管理 |
| クラウドを運用している | 10. クラウド・インフラ公式 |
| 最新の脆弱性を追いたい | 11. 最新の脆弱性情報、13・14. ニュース |

## 1. 公式な基礎（日本の公的機関・団体）

- **[IPA 情報セキュリティ](https://www.ipa.go.jp/security/)**
  全員向け。国内のセキュリティ対策の総本山で、ガイドライン・注意喚起・脆弱性対策情報がまとまっています。
- **[IPA 情報セキュリティ10大脅威](https://www.ipa.go.jp/security/10threats/)**
  経営層・管理者・一般利用者向け。その年に注目すべき脅威が組織と個人に分けて整理されており、社内教育の題材になります。
- **[IPA 安全なウェブサイトの作り方](https://www.ipa.go.jp/security/vuln/websecurity/about.html)**
  Web 開発者向け。SQL インジェクションや XSS などの典型的な脆弱性と対策を日本語で学べる定番資料です。
- **[JPCERT/CC](https://www.jpcert.or.jp/)**
  システム管理者・セキュリティ担当者向け。インシデント対応の調整機関で、注意喚起や技術文書を出しています。
- **[みんなで使おうサイバーセキュリティ・ポータルサイト（国家サイバー統括室）](https://security-portal.cyber.go.jp/)**
  一般利用者・教育担当者向け。分かりやすい啓発資料やハンドブックが揃っています。
- **[国民のためのサイバーセキュリティサイト（総務省）](https://www.soumu.go.jp/main_sosiki/cybersecurity/kokumin/)**
  一般利用者向け。パスワードや無線LANなど、基本対策を初心者向けに解説しています。
- **[警察庁 サイバー警察局](https://www.npa.go.jp/bureau/cyber/)**
  一般利用者・企業向け。最新の手口と、被害に遭ったときの相談窓口が分かります。
- **[フィッシング対策協議会](https://www.antiphishing.jp/)**
  一般利用者・企業の担当者向け。いま出回っているフィッシングの事例と報告窓口があります。

## 2. 公式な基礎（海外の公的機関・標準）

- **[CISA](https://www.cisa.gov/)**
  運用者・組織の担当者向け。米国のサイバーセキュリティ機関で、勧告やガイドを多数出しています。
- **[CVE](https://www.cve.org/)**
  全員向け。脆弱性に共通の識別番号を割り当てる仕組みの公式サイトです。
- **[NCSC（英国）](https://www.ncsc.gov.uk/)**
  組織の担当者・一般利用者向け。実践的で読みやすいガイダンスが揃っています。
- **[MITRE ATT&CK](https://attack.mitre.org/)**
  SOC・脅威分析の担当者向け。攻撃者の戦術と手法の知識ベースで、検知の網羅性の確認に使えます。
- **[CWE](https://cwe.mitre.org/)**
  開発者向け。脆弱性の「種類」の分類で、コードレビューの観点として使えます。

## 3. 一般の人も楽しめるハッカー・セキュリティの世界

専門知識がなくても、見て・遊んで・聞いて楽しめるものを集めました。家族や職場の人に勧めるのにも向いています。

- **[Phishing Quiz（Google Jigsaw）](https://phishingquiz.withgoogle.com/)**
  一般利用者向け。本物そっくりのメールを見て、フィッシングかどうかを見分ける練習ができます。
- **[Be Internet Awesome（Google）](https://beinternetawesome.withgoogle.com/)**
  子ども・保護者・先生向け。ネットの安全をゲーム「Interland」で学べます。
- **[Kaspersky Cyberthreat Real-Time Map](https://cybermap.kaspersky.com/)**
  誰でも向け。世界中で起きているサイバー攻撃の様子をリアルタイムの地図で眺められます。
- **[NICT NICTER Web](https://www.nicter.jp/)**
  誰でも向け。日本に届いている攻撃の通信を観測し、その様子をアニメーションで見られます。
- **[Darknet Diaries](https://darknetdiaries.com/)**
  誰でも向け。実際のハッキング事件を当事者の取材で描く英語のポッドキャストで、物語として楽しめます。
- **[Computerphile（YouTube）](https://www.youtube.com/@Computerphile)**
  誰でも向け。暗号やパスワードの仕組みなどを研究者がやさしく解説する動画です。
- **[Have I Been Pwned](https://haveibeenpwned.com/)**
  全員向け。自分のメールアドレスが過去の漏えいに含まれていないか確認できます。最初の一歩として家族にも勧めやすいサイトです。

## 4. 動画で学べるサイト

- **[IPA 映像で知る情報セキュリティ](https://www.ipa.go.jp/security/videos/list.html)**
  一般利用者・社内教育の担当者向け。標的型攻撃や内部不正などをドラマ仕立ての動画で学べ、研修にそのまま使えます。
- **[Microsoft Learn](https://learn.microsoft.com/ja-jp/training/)**
  クラウド・企業 IT の担当者向け。セキュリティの基礎から Azure の防御まで、無料の学習コースがあります。
- **[AWS Skill Builder](https://skillbuilder.aws/)**
  AWS 利用者向け。セキュリティの入門コースを含む無料のデジタル講座があります。
- **[Google Skills](https://www.skills.google/)**
  Google Cloud 利用者向け。セキュリティ関連のコースと実機演習があります。
- **[Professor Messer](https://www.professormesser.com/)**
  資格学習者向け。CompTIA Security+ の範囲を無料の動画講座で学べます。
- **[LiveOverflow（YouTube）](https://www.youtube.com/@LiveOverflow)**
  CTF・ハッキングの学習者向け。攻撃手法の仕組みを丁寧に解説する動画が多数あります。
- **[DEF CON（YouTube）](https://www.youtube.com/@DEFCONConference)**
  中級者以上向け。世界最大級のハッカーカンファレンスの講演動画です。

## 5. エンジニア向けガイド（OWASP と開発の指針）

- **[OWASP Top 10](https://owasp.org/projects/top-ten)**
  Web 開発者向け。Web アプリケーションの重大リスクの代表的なランキングです。
- **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)**
  開発者向け。認証・セッション・入力検証などのテーマ別に、実装の要点が簡潔にまとまっています。
- **[OWASP ASVS](https://asvs.owasp.org/)**
  開発者・レビュー担当者向け。アプリケーションのセキュリティ要件のチェックリストとして使えます。
- **[OWASP API Security Top 10](https://api-security.owasp.org/)**
  API 開発者向け。API 特有のリスクを整理しています。
- **[OWASP MAS（MASVS / MASTG）](https://mas.owasp.org/)**
  モバイルアプリ開発者・診断担当者向け。モバイルの要件と診断手法がまとまっています。
- **[GMO Flatt Security Blog](https://blog.flatt.tech/)**
  Web・クラウドの開発者向け。国内のセキュリティ企業による、脆弱性の仕組みや安全な実装の解説記事です。
- **[徳丸浩の日記](https://blog.tokumaru.org/)**
  Web 開発者向け。Web セキュリティの専門家による、脆弱性や事故の技術的な解説です。
- **[MDN Web セキュリティ](https://developer.mozilla.org/ja/docs/Web/Security)**
  Web 開発者向け。CSP や CORS などブラウザのセキュリティ機構の仕様と使い方を確認できます。
- **[GitHub Docs: コードセキュリティ](https://docs.github.com/ja/code-security)**
  GitHub 利用者向け。Dependabot、シークレットスキャン、コードスキャンの使い方です。
- **[passkeys.dev](https://passkeys.dev/)**
  開発者向け。パスキーを実装するためのリソースです。

## 6. 学習・演習サイト（CTF・ハンズオン）

- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)**
  Web 開発者・診断の学習者向け。Web の脆弱性を体系的に、演習付きで学べます。
- **[TryHackMe](https://tryhackme.com/)**
  初心者向け。ブラウザだけで手順に沿って学べる演習環境です。
- **[Hack The Box](https://www.hackthebox.com/)**
  ペネトレーションテストの学習者向け。実践的な攻略用マシンが揃っています。
- **[CyLab Security Academy（旧 picoCTF）](https://cylabacademy.org/)**
  学生・初心者向け。カーネギーメロン大学による無料の学習基盤で、入門向け CTF の picoCTF を引き継いでいます。
- **[CTFtime](https://ctftime.org/)**
  CTF の参加者向け。開催予定の大会と過去の解説（writeup）を探せます。
- **[OverTheWire](https://overthewire.org/wargames/)**
  初心者向け。Linux の基本から段階的に学べるウォーゲームです。
- **[ksnctf](https://ksnctf.sweetduet.info/)**
  日本語で学びたい初心者向け。常設型の CTF です。
- **[OWASP Juice Shop](https://owasp.org/projects/juice-shop)**
  学習者向け。わざと脆弱に作られた練習用 Web アプリケーションです。
- **[flaws.cloud](http://flaws.cloud/)**
  AWS 利用者向け。AWS のよくある設定ミスを攻略形式で学べます。
- **[SECCON](https://www.seccon.jp/)**
  CTF に挑戦したい人向け。国内最大級の CTF 大会とカンファレンスです。
- **[セキュリティ・キャンプ](https://www.security-camp.or.jp/)**
  学生向け。若手人材の育成プログラムで、講義資料も参考になります。
- **[CyberChef](https://gchq.github.io/CyberChef/)**
  解析担当者・学習者向け。エンコードや暗号処理をブラウザ上で組み合わせて試せるツールです。

## 7. 定番ツール

### Web・アプリの診断

- **[ZAP](https://www.zaproxy.org/)**
  開発者・診断初心者向け。無料の Web 脆弱性スキャナで、まず自分のアプリを診断するのに使えます。
- **[Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)**
  Web 診断の担当者向け。Web 診断の定番プロキシツールの無料版です。
- **[MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory)**
  Web 開発者向け。自分のサイトのセキュリティヘッダー設定を採点してくれます。
- **[Qualys SSL Labs](https://www.ssllabs.com/ssltest/)**
  インフラ担当者向け。TLS 設定を診断し、弱い暗号方式などを指摘してくれます。

### コード・依存関係

- **[Semgrep](https://semgrep.dev/)**
  開発者向け。ルールを書きやすい静的解析ツールです。
- **[Trivy](https://trivy.dev/)**
  開発者・インフラ担当者向け。コンテナイメージや IaC の脆弱性・設定ミスを検査できます。
- **[Gitleaks](https://github.com/gitleaks/gitleaks)**
  開発者向け。リポジトリに紛れ込んだシークレットを検出します。

### ネットワーク・解析・監視

- **[Nmap](https://nmap.org/)**
  インフラ担当者向け。ポートスキャンの定番で、公開しているサービスの確認に使えます。
- **[Wireshark](https://www.wireshark.org/)**
  ネットワーク担当者向け。通信の中身を解析するツールです。
- **[Kali Linux](https://www.kali.org/)**
  診断担当者・学習者向け。診断ツールが一式入った Linux ディストリビューションです。

## 8. AI 時代のセキュリティ

生成 AI を使う・作る側が押さえておきたい指針、攻撃手法の知識ベース、検査ツールです。

- **[OWASP GenAI Security Project（LLM Top 10）](https://genai.owasp.org/)**
  LLM アプリの開発者向け。プロンプトインジェクションや過剰な権限など、生成 AI 特有のリスクを整理しています。
- **[MITRE ATLAS](https://atlas.mitre.org/)**
  AI システムの開発者・防御担当者向け。AI を狙う攻撃手法の知識ベースで、ATT&CK と同じ形式で整理されています。
- **[AISI Japan（AIセーフティ・インスティテュート）](https://aisi.go.jp/)**
  AI を扱う企業・開発者向け。AI の安全性評価やレッドチーミングに関する日本のガイドを公開しています。
- **[Google Secure AI Framework（SAIF）](https://saif.google/)**
  AI を組み込むプロダクトの担当者向け。AI システムを安全に作るための枠組みと自己診断があります。
- **[promptfoo](https://www.promptfoo.dev/)**
  LLM アプリの開発者向け。プロンプトや AI アプリを自動でレッドチーミング・評価できるオープンソースツールです。

## 9. 企画・管理（方針・ガイドライン・体制づくり）

- **[経済産業省 サイバーセキュリティ政策](https://www.meti.go.jp/policy/netsecurity/)**
  経営層・企画担当者向け。「サイバーセキュリティ経営ガイドライン」など、経営として取り組むための指針があります。
- **[IPA 中小企業の情報セキュリティ対策ガイドライン](https://www.ipa.go.jp/security/guide/sme/about.html)**
  中小企業の経営者・担当者向け。何から手を付ければよいかを段階的に示し、規程のひな形も付いています。
- **[SECURITY ACTION](https://www.ipa.go.jp/security/security-action/)**
  中小企業向け。セキュリティ対策に取り組むことを自己宣言する制度で、最初の一歩の目安になります。
- **[個人情報保護委員会](https://www.ppc.go.jp/)**
  個人情報を扱う事業者向け。漏えい時の報告義務やガイドラインを確認できます。
- **[JPCERT/CC CSIRT マテリアル](https://www.jpcert.or.jp/csirt_material/)**
  CSIRT を立ち上げる担当者向け。組織内のインシデント対応体制の作り方の資料です。
- **[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)**
  管理者・経営層向け。組織のセキュリティ対策を体系立てて評価する枠組みです。
- **[CIS Controls](https://www.cisecurity.org/controls)**
  運用の企画担当者向け。優先して実施すべき対策の一覧で、対策の順番を決めるのに使えます。

## 10. クラウド・インフラ公式のセキュリティ情報

- **[AWS クラウドセキュリティ](https://aws.amazon.com/jp/security/)**
  AWS 利用者向け。AWS のセキュリティの考え方とサービスの入口です。
- **[AWS セキュリティ速報](https://aws.amazon.com/security/security-bulletins/)**
  AWS 利用者向け。AWS に影響する脆弱性の公式発表です。
- **[AWS Well-Architected セキュリティの柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html)**
  AWS の設計者向け。安全な構成を設計するための公式の指針です。
- **[Google Cloud セキュリティ情報](https://cloud.google.com/support/bulletins)**
  Google Cloud 利用者向け。影響する脆弱性の公式発表です。
- **[Google Cloud Security Best Practices Center](https://cloud.google.com/security/best-practices)**
  Google Cloud 利用者向け。公式のベストプラクティス集です。
- **[Microsoft Learn: Azure のセキュリティ](https://learn.microsoft.com/ja-jp/azure/security/)**
  Azure 利用者向け。Azure のセキュリティ機能と設計指針です。

## 11. 最新の脆弱性情報を追う

「いま何にパッチを当てるべきか」を判断するための情報源です。上から順に、日本語の公式情報 → 海外の公式情報 → 開発者向けデータベースの順に並べています。

### 日本語で追う

- **[JPCERT/CC 注意喚起](https://www.jpcert.or.jp/at/)**
  運用担当者向け。緊急度の高い脆弱性や攻撃の情報が出るので、定期的に確認すると対応漏れを防げます。
- **[IPA 重要なセキュリティ情報](https://www.ipa.go.jp/security/security-alert/)**
  運用担当者・一般利用者向け。広く使われている製品の緊急の脆弱性と対策を日本語で確認できます。
- **[JVN（Japan Vulnerability Notes）](https://jvn.jp/)**
  開発者・運用者向け。国内製品を中心とした脆弱性情報と対策を日本語で確認できます。

### 海外の公式情報

- **[CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)**
  脆弱性管理の担当者向け。実際に悪用が確認された脆弱性の一覧で、パッチ適用の優先度付けに使えます。
- **[NVD（National Vulnerability Database）](https://nvd.nist.gov/)**
  脆弱性管理の担当者向け。CVE ごとの深刻度（CVSS）などを確認できます。

### 製品ベンダーの公式発表

- **[Microsoft Security Response Center](https://www.microsoft.com/en-us/msrc)**
  Windows・Microsoft 製品の管理者向け。月例のセキュリティ更新の詳細を確認できます。
- **[Apple セキュリティリリース](https://support.apple.com/ja-jp/100100)**
  Apple 製品を管理する担当者向け。各 OS のセキュリティ更新の内容を確認できます。
- **[Chrome Releases](https://chromereleases.googleblog.com/)**
  ブラウザを管理する担当者向け。Chrome のセキュリティ修正を含むリリース情報です。

### 開発者向けデータベース

- **[GitHub Advisory Database](https://github.com/advisories)**
  開発者向け。npm や PyPI などのパッケージの脆弱性を検索できます。
- **[OSV](https://osv.dev/)**
  開発者向け。オープンソースの脆弱性を横断して検索できるデータベースです。

## 12. 怪しい URL・ファイルを調べる

- **[VirusTotal](https://www.virustotal.com/)**
  全員向け。怪しいファイルや URL を複数のウイルス対策エンジンで一度に調べられます。
- **[urlscan.io](https://urlscan.io/)**
  セキュリティ担当者向け。URL を安全にスキャンして、ページの中身や通信先を確認できます。

## 13. ニュース・ブログ（日本語）

- **[Security NEXT](https://www.security-next.com/)**
  担当者全員向け。国内のインシデントや脆弱性のニュースを日々追えます。
- **[piyolog](https://piyolog.hatenadiary.jp/)**
  担当者向け。国内のインシデントを公開情報から丁寧に整理しているブログです。
- **[@IT Security & Trust](https://atmarkit.itmedia.co.jp/ait/subtop/security/)**
  エンジニア向け。技術解説や連載が充実しています。
- **[JPCERT/CC Eyes](https://blogs.jpcert.or.jp/ja/)**
  解析担当者向け。JPCERT/CC による攻撃の分析記事です。
- **[トレンドマイクロ セキュリティブログ](https://www.trendmicro.com/ja_jp/research.html)**
  担当者向け。脅威リサーチの日本語記事です。

## 14. ニュース・ブログ（英語）

- **[The Hacker News](https://thehackernews.com/)**
  担当者向け。世界のセキュリティニュースの速報です。
- **[BleepingComputer](https://www.bleepingcomputer.com/)**
  担当者向け。ランサムウェアや脆弱性の報道が早いニュースサイトです。
- **[Krebs on Security](https://krebsonsecurity.com/)**
  担当者向け。サイバー犯罪の調査報道で知られるブログです。
- **[Schneier on Security](https://www.schneier.com/)**
  全員向け。暗号の専門家 Bruce Schneier による、セキュリティと社会に関する考察です。

## 15. 個人のセキュリティ・プライバシー

- **[2FA Directory](https://2fa.directory/)**
  一般利用者向け。各サービスが二要素認証に対応しているか一覧で確認できます。
- **[EFF Surveillance Self-Defense](https://ssd.eff.org/)**
  一般利用者・記者向け。プライバシーを守る実践的なガイドです。
- **[Privacy Guides](https://www.privacyguides.org/)**
  プライバシーを重視する一般利用者向け。ツールの選び方と設定のガイドです。

## 16. バグバウンティ・コミュニティ・イベント

- **[HackerOne Hacktivity](https://hackerone.com/hacktivity/overview)**
  研究者・開発者向け。公開された脆弱性報告を読めるので、実際の脆弱性の見つかり方を学べます。
- **[IssueHunt](https://issuehunt.io/)**
  国内の企業・研究者向け。日本発のバグバウンティ基盤です。
- **[IPA 脆弱性関連情報の届出](https://www.ipa.go.jp/security/todokede/vuln/)**
  脆弱性の発見者向け。国内で脆弱性を見つけたときの届出窓口です。
- **[CODE BLUE](https://codeblue.jp/)**
  中級者以上向け。日本発の国際セキュリティカンファレンスで、過去の講演資料も公開されています。
- **[DEF CON](https://defcon.org/)**
  中級者以上向け。世界最大級のハッカーカンファレンスで、講演資料のアーカイブがあります。
