---
title: "無料で役立つセキュリティ学習サイト221選【IPA・OWASPから動画・AI・ツールまで】"
emoji: "🛡️"
type: "tech"
topics: ["security", "owasp", "ipa", "cybersecurity", "ctf"]
published: false
---

無料で使えるセキュリティの学習サイト・情報源を、目的別にまとめました。各サイトについて「誰向けか」「どう役立つか」を1〜2行で添えています。

この記事について:

- 載せたのは、公的機関・標準化団体・オープンソース団体・セキュリティ企業・専門家本人など、**運営元がはっきりしているサイトだけ**です。まとめサイトや転載は入れていません（GitHub 上の定番リスト「awesome-○○」だけは、ツール探しの入口として載せています）
- すべて無料で使えます。一部のサービスは有料プランもありますが、無料の範囲で役立つものを選んでいます
- すべてのリンクは、2026年12月に実際にアクセスし、ページの題名や中身がサイト名と一致することを確認しています。確認しきれなかったサイトは載せていません（ボット対策でページが開けなかった一部のニュースサイトは、そのサイトの RSS で確認しました）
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
- **[国家サイバー統括室（旧 NISC）](https://www.cyber.go.jp/)**
  政策・組織の担当者向け。国のサイバーセキュリティ戦略や基準を確認できます。
- **[みんなで使おうサイバーセキュリティ・ポータルサイト（国家サイバー統括室）](https://security-portal.cyber.go.jp/)**
  一般利用者・教育担当者向け。分かりやすい啓発資料やハンドブックが揃っています。
- **[国民のためのサイバーセキュリティサイト（総務省）](https://www.soumu.go.jp/main_sosiki/cybersecurity/kokumin/)**
  一般利用者向け。パスワードや無線LANなど、基本対策を初心者向けに解説しています。
- **[警察庁 サイバー警察局](https://www.npa.go.jp/bureau/cyber/)**
  一般利用者・企業向け。最新の手口と、被害に遭ったときの相談窓口が分かります。
- **[フィッシング対策協議会](https://www.antiphishing.jp/)**
  一般利用者・企業の担当者向け。いま出回っているフィッシングの事例と報告窓口があります。
- **[NOTICE](https://notice.go.jp/)**
  IoT 機器の利用者向け。脆弱な設定の IoT 機器を調査し、利用者に注意喚起する取り組みです。

## 2. 公式な基礎（海外の公的機関・標準）

- **[CISA](https://www.cisa.gov/)**
  運用者・組織の担当者向け。米国のサイバーセキュリティ機関で、勧告やガイドを多数出しています。
- **[NIST CSRC](https://csrc.nist.gov/)**
  設計者・監査担当者向け。SP 800 シリーズなど、標準・ガイドラインの原典を読めます。
- **[NIST SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)**
  認証を設計する開発者向け。パスワードや多要素認証の要件の根拠になる文書です。
- **[CVE](https://www.cve.org/)**
  全員向け。脆弱性に共通の識別番号を割り当てる仕組みの公式サイトです。
- **[FIRST](https://www.first.org/)**
  インシデント対応チーム向け。CSIRT の国際フォーラムで、CVSS や EPSS もここが管理しています。
- **[NCSC（英国）](https://www.ncsc.gov.uk/)**
  組織の担当者・一般利用者向け。実践的で読みやすいガイダンスが揃っています。
- **[ENISA（欧州）](https://www.enisa.europa.eu/)**
  政策・組織の担当者向け。EU の脅威動向レポートやガイドラインがあります。
- **[Canadian Centre for Cyber Security](https://www.cyber.gc.ca/)**
  組織の担当者向け。カナダ政府によるガイダンスと勧告です。
- **[BSI（ドイツ）](https://www.bsi.bund.de/)**
  組織の担当者向け。IT 基本保護（IT-Grundschutz）などの基準があります。
- **[MITRE ATT&CK](https://attack.mitre.org/)**
  SOC・脅威分析の担当者向け。攻撃者の戦術と手法の知識ベースで、検知の網羅性の確認に使えます。
- **[MITRE D3FEND](https://d3fend.mitre.org/)**
  防御側の設計者向け。防御手法を体系化し、ATT&CK と対応付けています。
- **[CWE](https://cwe.mitre.org/)**
  開発者向け。脆弱性の「種類」の分類で、コードレビューの観点として使えます。
- **[CAPEC](https://capec.mitre.org/)**
  設計者・診断担当者向け。攻撃パターンの分類で、脅威分析に使えます。

## 3. 一般の人も楽しめるハッカー・セキュリティの世界

専門知識がなくても、見て・遊んで・聞いて楽しめるものを集めました。家族や職場の人に勧めるのにも向いています。

- **[Phishing Quiz（Google Jigsaw）](https://phishingquiz.withgoogle.com/)**
  一般利用者向け。本物そっくりのメールを見て、フィッシングかどうかを見分ける練習ができます。
- **[Be Internet Awesome（Google）](https://beinternetawesome.withgoogle.com/)**
  子ども・保護者・先生向け。ネットの安全をゲーム「Interland」で学べます。
- **[Kaspersky Cyberthreat Real-Time Map](https://cybermap.kaspersky.com/)**
  誰でも向け。世界中で起きているサイバー攻撃の様子をリアルタイムの地図で眺められます。
- **[Check Point Live Cyber Threat Map](https://threatmap.checkpoint.com/)**
  誰でも向け。攻撃の発信元と標的を地球儀の上に可視化しています。
- **[NICT NICTER Web](https://www.nicter.jp/)**
  誰でも向け。日本に届いている攻撃の通信を観測し、その様子をアニメーションで見られます。
- **[Darknet Diaries](https://darknetdiaries.com/)**
  誰でも向け。実際のハッキング事件を当事者の取材で描く英語のポッドキャストで、物語として楽しめます。
- **[Computerphile（YouTube）](https://www.youtube.com/@Computerphile)**
  誰でも向け。暗号やパスワードの仕組みなどを研究者がやさしく解説する動画です。
- **[AI Incident Database](https://incidentdatabase.ai/)**
  誰でも向け。AI が引き起こした実際の事故や問題の事例を集めたデータベースです。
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
- **[MIT OpenCourseWare 6.858 Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/)**
  基礎から理論を学びたい人向け。MIT の講義動画と資料が無料で公開されています。
- **[Stanford CS253 Web Security](https://web.stanford.edu/class/cs253/)**
  Web 開発者向け。スタンフォード大学の Web セキュリティ講義の資料です。
- **[Professor Messer](https://www.professormesser.com/)**
  資格学習者向け。CompTIA Security+ の範囲を無料の動画講座で学べます。
- **[LiveOverflow（YouTube）](https://www.youtube.com/@LiveOverflow)**
  CTF・ハッキングの学習者向け。攻撃手法の仕組みを丁寧に解説する動画が多数あります。
- **[John Hammond（YouTube）](https://www.youtube.com/@_JohnHammond)**
  初心者〜中級者向け。CTF の解説やマルウェア解析の実演動画です。
- **[IppSec（YouTube）](https://www.youtube.com/@ippsec)**
  ペネトレーションテストの学習者向け。Hack The Box のマシン攻略を手順通りに解説しています。
- **[DEF CON（YouTube）](https://www.youtube.com/@DEFCONConference)**
  中級者以上向け。世界最大級のハッカーカンファレンスの講演動画です。
- **[Black Hat（YouTube）](https://www.youtube.com/@BlackHatOfficialYT)**
  中級者以上向け。最新の攻撃研究の講演動画です。
- **[OWASP（YouTube）](https://www.youtube.com/@OWASPGLOBAL)**
  Web 開発者向け。OWASP のカンファレンス講演やプロジェクト紹介の動画です。
- **[SANS Webcasts](https://www.sans.org/webcasts/)**
  セキュリティ担当者向け。専門家による無料のウェビナーです。

## 5. エンジニア向けガイド（OWASP と開発の指針）

- **[OWASP](https://owasp.org/)**
  開発者全員向け。Web アプリケーションセキュリティのオープンなコミュニティです。
- **[OWASP Japan](https://owasp.org/chapters/japan)**
  日本のエンジニア向け。国内の勉強会や、OWASP 文書の日本語訳の情報があります。
- **[OWASP Top 10](https://owasp.org/projects/top-ten)**
  Web 開発者向け。Web アプリケーションの重大リスクの代表的なランキングです。
- **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)**
  開発者向け。認証・セッション・入力検証などのテーマ別に、実装の要点が簡潔にまとまっています。
- **[OWASP ASVS](https://asvs.owasp.org/)**
  開発者・レビュー担当者向け。アプリケーションのセキュリティ要件のチェックリストとして使えます。
- **[OWASP Web Security Testing Guide](https://owasp.org/projects/web-security-testing-guide)**
  診断担当者向け。Web アプリケーションの診断手順の網羅的なガイドです。
- **[OWASP API Security Top 10](https://api-security.owasp.org/)**
  API 開発者向け。API 特有のリスクを整理しています。
- **[OWASP MAS（MASVS / MASTG）](https://mas.owasp.org/)**
  モバイルアプリ開発者・診断担当者向け。モバイルの要件と診断手法がまとまっています。
- **[OWASP SAMM](https://owaspsamm.org/)**
  開発組織の責任者向け。ソフトウェア開発のセキュリティ成熟度を測る枠組みです。
- **[OWASP CycloneDX](https://cyclonedx.org/)**
  開発者・調達担当者向け。SBOM（ソフトウェア部品表）の標準形式です。
- **[GMO Flatt Security Blog](https://blog.flatt.tech/)**
  Web・クラウドの開発者向け。国内のセキュリティ企業による、脆弱性の仕組みや安全な実装の解説記事です。
- **[GMO Flatt Security](https://flatt.tech/)**
  開発組織向け。セキュリティ診断や開発者向けの学習サービスを提供する国内企業で、公開資料も参考になります。
- **[徳丸浩の日記](https://blog.tokumaru.org/)**
  Web 開発者向け。Web セキュリティの専門家による、脆弱性や事故の技術的な解説です。
- **[MDN Web セキュリティ](https://developer.mozilla.org/ja/docs/Web/Security)**
  Web 開発者向け。CSP や CORS などブラウザのセキュリティ機構の仕様と使い方を確認できます。
- **[web.dev（Safe and secure）](https://web.dev/explore/secure)**
  フロントエンド開発者向け。Google による、HTTPS や Cookie などの安全な実装のガイドです。
- **[OpenSSF](https://openssf.org/)**
  OSS の開発者・利用者向け。オープンソースのセキュリティ向上の取り組みと、開発者向けの無料講座があります。
- **[SLSA](https://slsa.dev/)**
  CI/CD の担当者向け。ビルドの改ざんを防ぐためのサプライチェーンの枠組みです。
- **[Sigstore](https://www.sigstore.dev/)**
  OSS の開発者向け。ソフトウェアの署名と検証を手軽に行う仕組みです。
- **[GitHub Docs: コードセキュリティ](https://docs.github.com/ja/code-security)**
  GitHub 利用者向け。Dependabot、シークレットスキャン、コードスキャンの使い方です。
- **[passkeys.dev](https://passkeys.dev/)**
  開発者向け。パスキーを実装するためのリソースです。
- **[security.txt](https://securitytxt.org/)**
  サイト運営者向け。脆弱性の報告窓口を示す標準ファイルの作り方です。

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
- **[VulnHub](https://www.vulnhub.com/)**
  学習者向け。手元で動かせる脆弱な仮想マシンを配布しています。
- **[OWASP Juice Shop](https://owasp.org/projects/juice-shop)**
  学習者向け。わざと脆弱に作られた練習用 Web アプリケーションです。
- **[DVWA（Damn Vulnerable Web Application）](https://github.com/digininja/DVWA)**
  学習者向け。手元で動かせる練習用の脆弱な Web アプリケーションです。
- **[Hacker101](https://www.hacker101.com/)**
  バグバウンティを始めたい人向け。HackerOne による無料の講座と CTF です。
- **[flaws.cloud](http://flaws.cloud/)**
  AWS 利用者向け。AWS のよくある設定ミスを攻略形式で学べます。
- **[CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat)**
  AWS 利用者向け。わざと脆弱に作った AWS 環境を自分のアカウントに構築して演習できます。
- **[Kubernetes Goat](https://madhuakula.com/kubernetes-goat/)**
  Kubernetes 運用者向け。わざと脆弱に作ったクラスターで攻撃と防御を学べます。
- **[SECCON](https://www.seccon.jp/)**
  CTF に挑戦したい人向け。国内最大級の CTF 大会とカンファレンスです。
- **[セキュリティ・キャンプ](https://www.security-camp.or.jp/)**
  学生向け。若手人材の育成プログラムで、講義資料も参考になります。
- **[SecHack365](https://sechack365.nict.go.jp/)**
  若手のつくり手向け。NICT による、1年かけてセキュリティの研究開発に取り組む育成事業です。
- **[CyberChef](https://gchq.github.io/CyberChef/)**
  解析担当者・学習者向け。エンコードや暗号処理をブラウザ上で組み合わせて試せるツールです。

## 7. ツールのまとめ・定番ツール

### まとめ

- **[CISA No-Cost Cybersecurity Services and Tools](https://www.cisa.gov/resources-tools/resources/no-cost-cybersecurity-services-and-tools)**
  組織の担当者向け。CISA が選んだ無料のセキュリティサービスとツールの一覧です。
- **[OWASP Free for Open Source Application Security Tools](https://community.owasp.org/Free_for_Open_Source_Application_Security_Tools)**
  OSS の開発者向け。オープンソースなら無料で使える診断ツールの一覧です。
- **[Kali Linux Tools](https://www.kali.org/tools/)**
  診断担当者向け。Kali に入っているツールの一覧と使い方です。
- **[awesome-security](https://github.com/sbilly/awesome-security)**
  全員向け。セキュリティのツールと資料を分野別に集めた GitHub のリストです。
- **[awesome-web-security](https://github.com/qazbnm456/awesome-web-security)**
  Web 開発者・診断担当者向け。Web セキュリティの資料とツールのリストです。
- **[awesome-pentest](https://github.com/enaqx/awesome-pentest)**
  診断担当者向け。ペネトレーションテストのツールと資料のリストです。
- **[HackTricks](https://hacktricks.wiki/)**
  診断担当者向け。攻撃手法と確認手順をまとめたリファレンスです。
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)**
  診断担当者向け。脆弱性の種類ごとの検証用ペイロード集です。
- **[GTFOBins](https://gtfobins.org/)**
  Linux 管理者・診断担当者向け。権限昇格などに悪用できる Unix コマンドの一覧で、権限設計の見直しに使えます。
- **[LOLBAS](https://lolbas-project.github.io/)**
  Windows 管理者・SOC 担当者向け。悪用される Windows 標準コマンドの一覧で、検知ルール作りに使えます。

### Web・アプリの診断

- **[ZAP](https://www.zaproxy.org/)**
  開発者・診断初心者向け。無料の Web 脆弱性スキャナで、まず自分のアプリを診断するのに使えます。
- **[Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)**
  Web 診断の担当者向け。Web 診断の定番プロキシツールの無料版です。
- **[Nuclei](https://github.com/projectdiscovery/nuclei)**
  運用者・診断担当者向け。テンプレートで既知の脆弱性を素早く検査できるスキャナです。
- **[MDN HTTP Observatory](https://developer.mozilla.org/en-US/observatory)**
  Web 開発者向け。自分のサイトのセキュリティヘッダー設定を採点してくれます。
- **[Qualys SSL Labs](https://www.ssllabs.com/ssltest/)**
  インフラ担当者向け。TLS 設定を診断し、弱い暗号方式などを指摘してくれます。
- **[CSP Evaluator](https://csp-evaluator.withgoogle.com/)**
  Web 開発者向け。Content Security Policy の弱点を評価してくれます。

### コード・依存関係

- **[Semgrep](https://semgrep.dev/)**
  開発者向け。ルールを書きやすい静的解析ツールです。
- **[CodeQL](https://codeql.github.com/)**
  開発者向け。コードをクエリで解析して脆弱性を見つける静的解析エンジンです。
- **[Trivy](https://trivy.dev/)**
  開発者・インフラ担当者向け。コンテナイメージや IaC の脆弱性・設定ミスを検査できます。
- **[OWASP Dependency-Check](https://owasp.org/projects/dependency-check)**
  開発者向け。依存ライブラリに既知の脆弱性がないか検査できます。
- **[OpenSSF Scorecard](https://scorecard.dev/)**
  OSS を採用する開発者向け。プロジェクトのセキュリティ慣行を自動で採点し、依存先の選定に使えます。
- **[Gitleaks](https://github.com/gitleaks/gitleaks)**
  開発者向け。リポジトリに紛れ込んだシークレットを検出します。
- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)**
  開発者向け。漏えいしたシークレットを検出し、有効かどうかも確認できます。

### ネットワーク・解析・監視

- **[Nmap](https://nmap.org/)**
  インフラ担当者向け。ポートスキャンの定番で、公開しているサービスの確認に使えます。
- **[Wireshark](https://www.wireshark.org/)**
  ネットワーク担当者向け。通信の中身を解析するツールです。
- **[Metasploit](https://www.metasploit.com/)**
  ペネトレーションテスト担当者向け。攻撃検証のフレームワークです。
- **[Kali Linux](https://www.kali.org/)**
  診断担当者・学習者向け。診断ツールが一式入った Linux ディストリビューションです。
- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)**
  マルウェア解析・リバースエンジニアリングの学習者向け。米国家安全保障局（NSA）が公開した逆アセンブラです。
- **[Wazuh](https://wazuh.com/)**
  小規模組織の運用者向け。オープンソースのログ監視・検知基盤です。
- **[osquery](https://osquery.io/)**
  端末管理の担当者向け。OS の状態を SQL で問い合わせて調べられます。

## 8. AI 時代のセキュリティ

生成 AI を使う・作る側が押さえておきたい指針、攻撃手法の知識ベース、検査ツールです。

### 指針・知識ベース

- **[OWASP GenAI Security Project（LLM Top 10）](https://genai.owasp.org/)**
  LLM アプリの開発者向け。プロンプトインジェクションや過剰な権限など、生成 AI 特有のリスクを整理しています。
- **[MITRE ATLAS](https://atlas.mitre.org/)**
  AI システムの開発者・防御担当者向け。AI を狙う攻撃手法の知識ベースで、ATT&CK と同じ形式で整理されています。
- **[AISI Japan（AIセーフティ・インスティテュート）](https://aisi.go.jp/)**
  AI を扱う企業・開発者向け。AI の安全性評価やレッドチーミングに関する日本のガイドを公開しています。
- **[UK AI Security Institute](https://www.aisi.gov.uk/)**
  研究者・開発者向け。英国政府による AI の安全性評価の研究成果です。
- **[Google Secure AI Framework（SAIF）](https://saif.google/)**
  AI を組み込むプロダクトの担当者向け。AI システムを安全に作るための枠組みと自己診断があります。
- **[Coalition for Secure AI（CoSAI）](https://www.coalitionforsecureai.org/)**
  AI を開発する組織向け。業界横断で AI のセキュリティの実践をまとめている団体です。
- **[MCP Security Best Practices](https://modelcontextprotocol.io/docs/draft/tutorials/security/security_best_practices)**
  AI エージェントを作る開発者向け。Model Context Protocol でツールをつなぐときの攻撃と対策です。

### 検査・演習ツール

- **[promptfoo](https://www.promptfoo.dev/)**
  LLM アプリの開発者向け。プロンプトや AI アプリを自動でレッドチーミング・評価できるオープンソースツールです。
- **[garak](https://github.com/NVIDIA/garak)**
  LLM の評価担当者向け。NVIDIA による、LLM の脆弱性を自動で探すスキャナです。
- **[PyRIT](https://github.com/Azure/PyRIT)**
  AI レッドチーム向け。Microsoft による、生成 AI のリスクを探るためのフレームワークです。
- **[Inspect](https://inspect.aisi.org.uk/)**
  AI の評価担当者向け。UK AI Security Institute が公開している、AI モデルの評価フレームワークです。

## 9. 企画・管理（方針・ガイドライン・体制づくり）

- **[経済産業省 サイバーセキュリティ政策](https://www.meti.go.jp/policy/netsecurity/)**
  経営層・企画担当者向け。「サイバーセキュリティ経営ガイドライン」など、経営として取り組むための指針があります。
- **[IPA 中小企業の情報セキュリティ対策ガイドライン](https://www.ipa.go.jp/security/guide/sme/about.html)**
  中小企業の経営者・担当者向け。何から手を付ければよいかを段階的に示し、規程のひな形も付いています。
- **[SECURITY ACTION](https://www.ipa.go.jp/security/security-action/)**
  中小企業向け。セキュリティ対策に取り組むことを自己宣言する制度で、最初の一歩の目安になります。
- **[IPA 情報セキュリティ白書](https://www.ipa.go.jp/publish/wp-security/)**
  企画担当者向け。1年間の国内外の動向がまとまっており、施策の根拠資料に使えます。
- **[IPA 情報処理安全確保支援士](https://www.ipa.go.jp/jinzai/riss/)**
  担当者のキャリアを考える人向け。セキュリティの国家資格の制度と試験情報です。
- **[個人情報保護委員会](https://www.ppc.go.jp/)**
  個人情報を扱う事業者向け。漏えい時の報告義務やガイドラインを確認できます。
- **[JPCERT/CC CSIRT マテリアル](https://www.jpcert.or.jp/csirt_material/)**
  CSIRT を立ち上げる担当者向け。組織内のインシデント対応体制の作り方の資料です。
- **[日本シーサート協議会（NCA）](https://www.nca.gr.jp/)**
  CSIRT の担当者向け。国内の CSIRT 同士の連携の場で、公開資料もあります。
- **[JNSA 日本ネットワークセキュリティ協会](https://www.jnsa.org/)**
  企画担当者向け。調査報告書、インシデント被害の調査、人材定義の資料を公開しています。
- **[ISOG-J](https://isog-j.org/)**
  SOC・セキュリティ運用の企画担当者向け。運用の業務やスキルを整理した文書が参考になります。
- **[ISMS-AC](https://isms.jp/)**
  認証取得を検討する組織向け。ISMS（ISO/IEC 27001）認証制度の公式情報です。
- **[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)**
  管理者・経営層向け。組織のセキュリティ対策を体系立てて評価する枠組みです。
- **[CIS Controls](https://www.cisecurity.org/controls)**
  運用の企画担当者向け。優先して実施すべき対策の一覧で、対策の順番を決めるのに使えます。
- **[CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)**
  インフラ担当者向け。OS やクラウドの安全な設定値の基準です。
- **[NCSC Board Toolkit](https://www.ncsc.gov.uk/collection/board-toolkit)**
  経営層向け。取締役会でセキュリティを議論するための教材です。

## 10. クラウド・インフラ公式のセキュリティ情報

- **[AWS クラウドセキュリティ](https://aws.amazon.com/jp/security/)**
  AWS 利用者向け。AWS のセキュリティの考え方とサービスの入口です。
- **[AWS セキュリティ速報](https://aws.amazon.com/security/security-bulletins/)**
  AWS 利用者向け。AWS に影響する脆弱性の公式発表です。
- **[AWS Well-Architected セキュリティの柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html)**
  AWS の設計者向け。安全な構成を設計するための公式の指針です。
- **[AWS Security Blog](https://aws.amazon.com/blogs/security/)**
  AWS 利用者向け。設定のベストプラクティスや新機能を紹介しています。
- **[Google Cloud セキュリティ](https://cloud.google.com/security)**
  Google Cloud 利用者向け。Google Cloud のセキュリティの考え方とサービスの入口です。
- **[Google Cloud セキュリティ情報](https://cloud.google.com/support/bulletins)**
  Google Cloud 利用者向け。影響する脆弱性の公式発表です。
- **[Google Cloud Security Best Practices Center](https://cloud.google.com/security/best-practices)**
  Google Cloud 利用者向け。公式のベストプラクティス集です。
- **[Microsoft Learn: Azure のセキュリティ](https://learn.microsoft.com/ja-jp/azure/security/)**
  Azure 利用者向け。Azure のセキュリティ機能と設計指針です。
- **[Microsoft cloud security benchmark](https://learn.microsoft.com/ja-jp/security/benchmark/azure/)**
  Azure 利用者向け。クラウドの安全な構成の基準です。
- **[Cloudflare Blog: Security](https://blog.cloudflare.com/tag/security/)**
  Web・インフラ担当者向け。DDoS や Web 攻撃の動向と技術解説です。
- **[GitHub Security](https://github.com/security)**
  GitHub 利用者向け。GitHub の安全対策と報告窓口の入口です。
- **[Firebase Security Rules](https://firebase.google.com/docs/rules)**
  Firebase 開発者向け。データベースの公開設定ミスを防ぐためのルールの書き方です。
- **[Kubernetes Security](https://kubernetes.io/docs/concepts/security/)**
  Kubernetes 運用者向け。公式のセキュリティ概念と設定ガイドです。
- **[Cloud Security Alliance](https://cloudsecurityalliance.org/)**
  クラウドを利用・提供する組織向け。クラウド統制のマトリクス（CCM）などがあります。
- **[CSA ジャパン](https://www.cloudsecurityalliance.jp/)**
  日本の組織向け。CSA の文書の日本語訳と国内の活動です。
- **[Prowler](https://github.com/prowler-cloud/prowler)**
  クラウド運用者向け。AWS・Azure・Google Cloud の設定を基準に照らして点検するツールです。

## 11. 最新の脆弱性情報を追う

「いま何にパッチを当てるべきか」を判断するための情報源です。上から順に、日本語の公式情報 → 海外の公式情報 → 開発者向けデータベースの順に並べています。

### 日本語で追う

- **[JPCERT/CC 注意喚起](https://www.jpcert.or.jp/at/)**
  運用担当者向け。緊急度の高い脆弱性や攻撃の情報が出るので、定期的に確認すると対応漏れを防げます。
- **[IPA 重要なセキュリティ情報](https://www.ipa.go.jp/security/security-alert/)**
  運用担当者・一般利用者向け。広く使われている製品の緊急の脆弱性と対策を日本語で確認できます。
- **[JVN（Japan Vulnerability Notes）](https://jvn.jp/)**
  開発者・運用者向け。国内製品を中心とした脆弱性情報と対策を日本語で確認できます。
- **[JVN iPedia](https://jvndb.jvn.jp/)**
  脆弱性管理の担当者向け。国内外の脆弱性情報を日本語で検索できるデータベースです。2026年12月時点ではサービスを停止しており、12月下旬の再開予定と告知されています。

### 海外の公式情報

- **[CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)**
  脆弱性管理の担当者向け。実際に悪用が確認された脆弱性の一覧で、パッチ適用の優先度付けに使えます。
- **[CISA Cybersecurity Advisories](https://www.cisa.gov/news-events/cybersecurity-advisories)**
  運用担当者向け。米国政府による勧告と、悪用中の脆弱性の注意喚起です。
- **[NVD（National Vulnerability Database）](https://nvd.nist.gov/)**
  脆弱性管理の担当者向け。CVE ごとの深刻度（CVSS）などを確認できます。
- **[FIRST EPSS](https://www.first.org/epss/)**
  脆弱性管理の担当者向け。脆弱性が今後悪用される確率の予測値で、優先度付けに使えます。
- **[cvefeed.io](https://cvefeed.io/)**
  担当者向け。新しく公開された CVE を時系列や注目度で一覧でき、話題の脆弱性を素早く把握できます。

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
- **[Snyk Vulnerability Database](https://security.snyk.io/)**
  開発者向け。パッケージごとの脆弱性と修正版を確認できます。
- **[Go Vulnerability Database](https://pkg.go.dev/vuln/)**
  Go 開発者向け。Go モジュールの脆弱性情報です。
- **[RustSec Advisory Database](https://rustsec.org/)**
  Rust 開発者向け。クレートの脆弱性情報です。
- **[Exploit Database](https://www.exploit-db.com/)**
  診断担当者向け。公開されている攻撃コードのアーカイブで、悪用の容易さを判断する材料になります。

## 12. 脅威インテリジェンス・調査ツール

- **[VirusTotal](https://www.virustotal.com/)**
  全員向け。怪しいファイルや URL を複数のウイルス対策エンジンで一度に調べられます。
- **[urlscan.io](https://urlscan.io/)**
  セキュリティ担当者向け。URL を安全にスキャンして、ページの中身や通信先を確認できます。
- **[Shodan](https://www.shodan.io/)**
  インフラ担当者向け。インターネットに公開された機器を検索でき、自組織の露出の確認に使えます。
- **[Censys](https://censys.com/)**
  インフラ担当者向け。公開ホストや証明書を検索でき、攻撃面の把握に使えます。
- **[GreyNoise](https://viz.greynoise.io/)**
  SOC 担当者向け。インターネット全体を無差別にスキャンしている IP を判別でき、アラートの選別に役立ちます。
- **[abuse.ch URLhaus](https://urlhaus.abuse.ch/)**
  SOC 担当者向け。マルウェア配布に使われている URL の一覧です。
- **[abuse.ch MalwareBazaar](https://bazaar.abuse.ch/)**
  解析担当者向け。マルウェア検体の共有データベースです。
- **[abuse.ch ThreatFox](https://threatfox.abuse.ch/)**
  SOC 担当者向け。侵害の痕跡（IoC）の共有基盤です。
- **[LevelBlue Open Threat Exchange（旧 AlienVault OTX）](https://otx.alienvault.com/)**
  脅威分析の担当者向け。コミュニティで共有されている脅威情報を検索できます。
- **[Hybrid Analysis](https://www.hybrid-analysis.com/)**
  解析担当者向け。無料のサンドボックスでファイルの挙動を確認できます。
- **[ANY.RUN](https://any.run/)**
  解析担当者向け。対話的に操作できるサンドボックスです。
- **[crt.sh](https://crt.sh/)**
  インフラ担当者向け。証明書の透明性ログを検索でき、自社ドメインの不審な証明書を見つけられます。
- **[Spamhaus](https://www.spamhaus.org/)**
  メール管理者向け。スパムやボットネットのブロックリストを提供しています。

## 13. ニュース・ブログ（日本語）

- **[Security NEXT](https://www.security-next.com/)**
  担当者全員向け。国内のインシデントや脆弱性のニュースを日々追えます。
- **[ScanNetSecurity](https://scan.netsecurity.ne.jp/)**
  担当者向け。国内のセキュリティニュースと解説記事です。
- **[piyolog](https://piyolog.hatenadiary.jp/)**
  担当者向け。国内のインシデントを公開情報から丁寧に整理しているブログです。
- **[@IT Security & Trust](https://atmarkit.itmedia.co.jp/ait/subtop/security/)**
  エンジニア向け。技術解説や連載が充実しています。
- **[JPCERT/CC Eyes](https://blogs.jpcert.or.jp/ja/)**
  解析担当者向け。JPCERT/CC による攻撃の分析記事です。
- **[トレンドマイクロ セキュリティブログ](https://www.trendmicro.com/ja_jp/research.html)**
  担当者向け。脅威リサーチの日本語記事です。
- **[ラック LAC WATCH](https://www.lac.co.jp/lacwatch/)**
  担当者向け。国内のセキュリティ企業による解説・注意喚起です。

## 14. ニュース・ブログ（英語）

- **[The Hacker News](https://thehackernews.com/)**
  担当者向け。世界のセキュリティニュースの速報です。
- **[BleepingComputer](https://www.bleepingcomputer.com/)**
  担当者向け。ランサムウェアや脆弱性の報道が早いニュースサイトです。
- **[Krebs on Security](https://krebsonsecurity.com/)**
  担当者向け。サイバー犯罪の調査報道で知られるブログです。
- **[Dark Reading](https://www.darkreading.com/)**
  担当者・管理者向け。業界ニュースと解説です。
- **[SecurityWeek](https://www.securityweek.com/)**
  担当者向け。業界ニュースです。
- **[The Record](https://therecord.media/)**
  担当者向け。サイバー犯罪や国家による攻撃に関する報道です。
- **[Schneier on Security](https://www.schneier.com/)**
  全員向け。暗号の専門家 Bruce Schneier による、セキュリティと社会に関する考察です。
- **[SANS Internet Storm Center](https://isc.sans.edu/)**
  SOC 担当者向け。日々の観測に基づく短い分析記事です。
- **[Google Project Zero](https://projectzero.google/)**
  研究者・上級者向け。脆弱性研究の詳細な技術記事です。
- **[Google Threat Intelligence Blog](https://cloud.google.com/blog/topics/threat-intelligence)**
  脅威分析の担当者向け。Mandiant などによる攻撃グループの分析です。
- **[Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/)**
  担当者向け。Microsoft による脅威分析と製品のセキュリティ情報です。
- **[Cisco Talos](https://blog.talosintelligence.com/)**
  脅威分析の担当者向け。マルウェアと攻撃キャンペーンの分析です。
- **[Unit 42（Palo Alto Networks）](https://unit42.paloaltonetworks.com/)**
  脅威分析の担当者向け。脅威リサーチの記事です。
- **[Securelist（Kaspersky）](https://securelist.com/)**
  脅威分析の担当者向け。マルウェア解析の記事です。
- **[The DFIR Report](https://thedfirreport.com/)**
  インシデント対応の担当者向け。実際の侵入事例を時系列で詳細に解説しています。

## 15. 個人のセキュリティ・プライバシー

- **[2FA Directory](https://2fa.directory/)**
  一般利用者向け。各サービスが二要素認証に対応しているか一覧で確認できます。
- **[FIDO Alliance](https://fidoalliance.org/)**
  認証を設計する担当者向け。パスキーなどのパスワードレス認証の標準化団体です。
- **[EFF Surveillance Self-Defense](https://ssd.eff.org/)**
  一般利用者・記者向け。プライバシーを守る実践的なガイドです。
- **[Privacy Guides](https://www.privacyguides.org/)**
  プライバシーを重視する一般利用者向け。ツールの選び方と設定のガイドです。

## 16. バグバウンティ・コミュニティ・イベント

- **[HackerOne Hacktivity](https://hackerone.com/hacktivity/overview)**
  研究者・開発者向け。公開された脆弱性報告を読めるので、実際の脆弱性の見つかり方を学べます。
- **[Bugcrowd](https://www.bugcrowd.com/)**
  研究者・企業向け。バグバウンティの基盤です。
- **[IssueHunt](https://issuehunt.io/)**
  国内の企業・研究者向け。日本発のバグバウンティ基盤です。
- **[IPA 脆弱性関連情報の届出](https://www.ipa.go.jp/security/todokede/vuln/)**
  脆弱性の発見者向け。国内で脆弱性を見つけたときの届出窓口です。
- **[CODE BLUE](https://codeblue.jp/)**
  中級者以上向け。日本発の国際セキュリティカンファレンスで、過去の講演資料も公開されています。
- **[Hardening Project](https://wasforum.jp/hardening-project/)**
  運用担当者向け。攻撃を受けるシステムをチームで守り抜く競技形式の演習です。
- **[DEF CON](https://defcon.org/)**
  中級者以上向け。世界最大級のハッカーカンファレンスで、講演資料のアーカイブがあります。
