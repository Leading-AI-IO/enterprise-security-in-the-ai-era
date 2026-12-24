# パッチの向こう側 ── AI時代のエンタープライズ・セキュリティを、世界の提言から読む

"The race to prevent intrusion is being lost to the attackers on speed. The only things a company can decide for itself are three: what to hold, when to notice and how to tell. And these three are the thinnest part of the world's proposals." <br>
（侵入を防ぐ競争は、速度で攻撃側に負けている。会社が自分で決められるのは「何を持つか」「いつ気づくか」「どう伝えるか」の三つだけであり、この三つは世界の提言の中で最も薄い）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24237814.svg)](https://doi.org/10.5281/zenodo.24237814)
[![Proposals](https://img.shields.io/badge/Proposals-224-informational)](data/proposals.csv)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--11--18-brightgreen)](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)

<p align="left">
  <img src="./assets/ogp_design.png" width="80%">
</p>

*Read this in other languages: [English](README_en.md)*

---

> **定義｜What is Where the Patch Ends**
>
> **本書とは**、山内怜史（Satoshi Yamauchi）による、AI時代のエンタープライズ・セキュリティについて
> 世界の8種類の発行元（政府・公的機関、標準団体、AI企業、セキュリティ企業、保険会社、学術、
> 個人の有識者、規制当局）が2025年から2026年にかけて書いた提言を、**一次資料のURLを著者が
> 開いて本文で確かめたものだけ**台帳に並べ、そこから会社が決められることを示す更新型の提言書である。
> 第1版（2026年10月30日）の台帳は263行、うち本文の集計対象は一次資料で確かめた211件（90件は著者が、121件は著者の指示でAI調査の補助が開いて文言を照合し、記録を台帳に残した）。
> 第1部と第2部は断定しない。攻撃側が分で動き防御側が日で動くこと、提言の中身はAI以前と同じだと
> 発行元自身が書いていること、修正が間に合わない期間の手当てが効果の実証なしに制度になったことを、
> 一次資料の言葉で記録し、211件の提言の合意・対立・空白を数える。第3部から著者の主張に入る。
> 効くかどうかが測られていない中で、攻撃が成功しても意味を持ち、会社が他者の協力なしに決められる
> ことを探すと、**何を持つか、いつ気づくか、どう伝えるか**の三つが残り、この三つが世界の提言の中で
> 最も薄い。第4部は、決めたことが止める判断・委託先との契約・稟議と保険と取締役会をどう通るかを書く。
> 本書は、どの対策が攻撃を防ぐかを書かず、AIが漏えいの原因だとも書かず、予測もしない。
> 終章に置くのは、次の版で数え直す16の指標である。姉妹書『The Japan Breach Registry 2026』
> （事実の台帳）と対をなす。
>
> **This book**, by Satoshi Yamauchi, lines up the proposals on enterprise security in the AI era
> written in 2025–2026 by eight kinds of issuer — governments and public bodies, standards bodies,
> AI companies, security companies, insurers, academia, individual experts and regulators — **admitting
> only those whose primary source the author opened and verified in the text**, and from that ledger
> shows what a company can decide. The first edition (30 October 2026) holds 263 rows, of which 211
> verified proposals are counted in the text. Parts 1 and 2 assert nothing: they record, in the words
> of the primary sources, that attackers move in minutes while defenders move in days, that the issuers
> themselves wrote that their proposals are "not new", and that the stop-gap for the period when a fix
> is not in time was written into law without measured evidence, and they count where the 211 proposals
> agree, conflict and fall silent. Part 3 is where the author's claims begin: with no proposal's effect
> measured, the things that still mean something when the attack succeeds and that a company can decide
> without anyone's cooperation come down to three — **what to hold, when to notice and how to tell** —
> and these three are the thinnest part of the world's proposals. Part 4 follows those decisions through
> the decision to stop, the vendor contract, and the approval, the insurance and the board. The book does
> not say which measures prevent attacks, does not say AI caused the breaches, and makes no forecast; the
> conclusion sets out sixteen indicators to be recounted in the next edition. It is the companion to
> *The Japan Breach Registry 2026*, the ledger of facts.
>
> **管理と責任 / Governance**：台帳に書くのは著者一人である。本文の集計に入る基準は「一次資料のURLを
> 著者が開き、提言の文言を本文で確かめたこと」の1つであり（階層T1・T2）、確かめられていない行は
> T3として台帳に残すが数えない。第3部以降の提言は著者の主張であり、一次資料の記述とは分けて書く。
> 一次資料の開封は著者が行うが、第1版では121件を著者の指示でAI調査の補助（サブエージェント）が開いて文言を照合し、
> その記録を各行に残した（付録A-3）。著者が直接開いていない行は台帳で区別できる。
> 著者はセキュリティの専門家ではなく、AIが事業と組織をどう変えるかを書いてきたAIストラテジストである。
> 読者ができるのは、台帳を検証すること、誤りを指摘すること、一次資料の所在を知らせることである。
> The author is the sole writer. One criterion admits a row into the count — the author opened the
> primary source and verified the wording (tiers T1 and T2); unverified rows stay in the ledger as T3
> and are not counted. The claims from Part 3 onward are the author's and are kept apart from what the
> sources say. The author is not a security specialist but an AI strategist. Readers verify, report
> errors, and point to primary sources.
>
> *著者・全書籍一覧 / Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 概要

2026年の秋、日本で個人情報の漏えいが立て続けに公表された。著者はそれを公表文の原文のまま1通ずつ台帳に並べ、姉妹書『The Japan Breach Registry 2026』として公開した。第3版で71通になった。（2026年11月3日追記）台帳は第4版（2026年11月3日）で300通になった。本書の本文が引く公表文の数字は、断りのない限り第3版の71通に基づく。

台帳を閉じたあとに、1つの問いが残った。**では、会社は何を決めるのか。** 公表文を書いた71の組織は、どれも対策をしていた。多要素認証、パッチ、委託先の管理。世界の提言が言うことは、やっていた。それでも漏れた。漏れたあと、会社が書けたのは「不正アクセスを受けた」「漏えいした可能性を否定できない」だった。

**本書は、この問いに答えるために、世界の提言を集めた。**

### 提言台帳

8種類の発行元が2025年から2026年にかけて書いた提言を、一次資料のURLを開いて本文で確かめたものだけ、台帳 `data/proposals.csv` にした。第1版で263行、うち集計対象は211件（階層T1・T2の非統合行）。提言は9種類（K1〜K9）に分類し、日本の台帳の侵入経路との対応を1行ごとに書いた。

集めた提言を、3つの問いで読んだ。どこで一致しているか（第4章）、どこで食い違っているか（第5章）、どこが空白か（第6章）。**211件のうち、効果を測ったと記録したものは14件、本書の基準（企業の実環境で対策の有無を比べた測定）に当たるものは0件である。データの最小化（K5）は副分類を含めて13件で9種類中最少、書いているのは政府・公的機関と保険1件だけである。**

### 会社が決められる三つ

答えは、空白にあった。提言が厚いのは、攻撃を防ぐ側である。脆弱性の修正、多要素認証、検知の製品。薄いのは、攻撃が成功したあとに意味を持つ側である。

- **持たない（第7章）**：持っている量が、漏れうる最大値を決める
- **気づく（第8章）**：記録があるかどうかが、実際の漏えいをその最大値の内側で絞れるかを決める。ログの保持期間を日数で定めた提言は、インドCERT-Inの1件だけである
- **伝える（第9章）**：絞れるかどうかが、速く上限で知らせるか、絞ってから知らせるかの選択肢を決める。日本の公表文71通は、上限で出した18通、記録で絞った24通、件数を書けなかった14通、どちらとも読めない15通に分かれた

三つは独立ではなく連鎖であり、どれも技術ではなく、決めることである。

### 会社の中で通す

決めたことは、会社の中の三つの場所を通る。止める判断（第10章。日本の金融庁・日本銀行が経営トップに事前の基準を求めた、本書の収集の範囲で類例のない提言）、委託先との契約（第11章。日本では契約自体がない会社が監督の対象になっている）、稟議・保険・取締役会（第12章。通るのは効果の証拠ではなく、自社の数字である）。第4部で新しい決定は増えない。

### 本書が断定しないこと

どの対策が攻撃を防ぐかを、本書は書かない。測った資料がない。「修正できない期間は、代替の防御で攻撃を防げる」を、どの提言の前提にも置かない。AIが漏えいの原因だとは書かない。日本が世界より遅れているとは書かない。公表文を書いた組織を評価しない。そして、次に何が起きるかを予測しない。予測を記録する場所は、別の台帳『The AI Forecast Registry』にある。

---

## 📊 台帳データ

| ファイル | 位置づけ | 内容 |
| --- | --- | --- |
| [proposals.csv](./data/proposals.csv) | **正本** | 提言台帳。263行・18列（UTF-8 BOM付き）。列の定義は付録A-2、数え方は付録A-4 |
| [proposals_en.csv](./data/proposals_en.csv) | 英訳 | （2026年11月15日追記）<br>提言台帳の英訳。263行・18列で、列名・列の順・行の順は `proposals.csv` と同じ。英語読者向け。正本は `proposals.csv` |
| [count_proposals.py](./scripts/count_proposals.py) | 集計スクリプト | 正本から、終章の指標表と第4章・第6章の件数を数え直す。ファイルは変更しない |

（2026年11月15日追記）<br>
**英訳の台帳について。** `data/proposals_en.csv` は、`data/proposals.csv` の英訳で、日本語を読めない読者が台帳を読めるように足した。列名・列の順・行の順は同じで、`proposal`、`issuer`、`medium`、`target`、`industry`、`k`、`route`、`status`、`evidence`、`limits` の10列の値を英語にし、`new_id`、`src`、`src_id`、`type`、`tier`、`urls`、`merged_into`、`also_in` はそのまま写した。正本は `proposals.csv` で、数え直しも `proposals.csv` から行う（`scripts/count_proposals.py` は `proposals.csv` を読み、変更していない）。出典が英語の引用は原文のまま、出典が日本語の引用は `proposal` 列で訳文とし「(translated from Japanese)」を付けた。`issuer` 列の日本語資料の題名の訳には「(title translated)」を付けた。フランス語・韓国語の出典は、原文に訳を添えた。訳は著者がAIの補助を受けて作り、数字とURLは `proposals.csv` と機械で照合したが、第三者の翻訳者による確認は受けていない。訳が `proposals.csv` と食い違うときは、`proposals.csv` を正とする。

**本書の更新は3か所に限る。** 提言台帳 `data/proposals.csv`、付録B（検証記録）、終章の指標表。本文の数字は各章冒頭の「第N版時点」欄とこの3か所から参照し、本文の文章を変えるときは変更箇所の直前に「（YYYY年M月D日追記／訂正）」を置く。読者は本文を読まずに `data/proposals.csv` だけを開いてもよい。

---

## 📄 ドキュメント

| ファイル | 言語 | 内容 |
| --- | --- | --- |
| [enterprise-security-in-the-ai-era_JP.md](./docs/jp/enterprise-security-in-the-ai-era_JP.md) | 🇯🇵 日本語 | 本文（日本語版）。序章・4部12章・終章・付録A/B、図17点 |
| [enterprise-security-in-the-ai-era_EN.md](./docs/en/enterprise-security-in-the-ai-era_EN.md) | 🇺🇸 English | 本文（英語版） |
| [UPDATE_RUNBOOK.md](./docs/UPDATE_RUNBOOK.md) | 🇯🇵 日本語 | 更新手順書。台帳に書くのは著者一人であり、その運用手順を公開している |
| [UPDATE_RUNBOOK_en.md](./docs/UPDATE_RUNBOOK_en.md) | 🇺🇸 English | （2026年11月15日追記）<br>更新手順書の英訳。正本は日本語版 |

---

## 🔄 更新履歴

| 日付 | 版 | 内容 |
| --- | --- | --- |
| 2026-10-30 | v1.0 | 第1版。提言台帳263行（集計対象211件、T3 39行）。序章・第1〜12章・終章・付録A/B。日本語版・英語版 |
| 2026-10-30 | v1.0（訂正） | 公開後の同日訂正。①「効果測定あり」の記述を第6章の内訳に揃えた（記録上14件、本書の基準では0件。第12章・終章・図2点・付録A-4）。②T1・T2の121行に開封の記録を追記し、開封の主体（著者90件／AI調査の補助121件）を付録A-3・B-3に明記。空だったURL6行を補記。③第7〜12章の冒頭に「この章が拠って立つ数字」欄を追加。本文冒頭に目次を追加。行の削除・階層の変更なし |
| 2026-11-03 | v1.0（追記） | 姉妹書『The Japan Breach Registry 2026』第4版（300行）の反映。終章の指標表に列を追加（指標8：300通、指標9：74通。指標10〜12：50通・72通・94通。指標14は未集計）。付録Bに、追加した229行の第9章の分類を追記。第11章の「この章が拠って立つ数字」と本文に、委託先179行／300行を追記。序章に、本文の公表文の数字が第3版の71通に基づくことを追記。提言台帳の変更なし |
| 2026-11-15 | v1.1 | Zenodoアーカイブ版。本文は第1版に11月3日の追記を加えたもの。「第1版」という版の呼び方は変えず、v1.1はアーカイブ用のリリース番号。（2026年11月15日追記）<br>英語読者向けに、提言台帳の英訳 `data/proposals_en.csv`（263行・18列）と、更新手順書の英訳 `docs/UPDATE_RUNBOOK_en.md` を追加。`data/proposals.csv`、本文、集計スクリプトは変更なし。（2026年11月15日訂正）<br>「Last Updated」バッジが2026-10-30のままだったため、2026-11-15に訂正。.zenodo.jsonとCITATION.cffを追加 |
| 2026-11-18 | v1.2 | Zenodoアーカイブ版。本文は第1版に11月3日と11月18日の追記を加えたもの。「第1版」という版の呼び方は変えず、v1.2はアーカイブ用のリリース番号。（2026年11月18日追記）<br>提言台帳に18行を追記（A-108〜A-117、B-021、C-026〜C-030、D-030、E-021）。2026年10月30日より後に公表された提言（日本政府「サイバーセキュリティ緊急対策パッケージ」11月6日、英NCSCの評価と年次報告11月3日、CSA 11月6日、Microsoft 11月11日、Palo Alto Networks 11月16日など）と、第1版の収集から漏れていた提言（Anthropic 10月6日・8日、Google 9月2日、ファイブ・アイズ共同ガイダンス10月22日、Munich Re 10月22日）。台帳281行、集計対象224件（T1 84／T2 140）、T3 44行。K5は13件から15件。13行はAI調査の補助が開き、著者の直接の開封は付録A-7の9に残る。終章の指標表に列を追加、第6章・第7章の数字に追記。`data/proposals_en.csv` にも同じ18行。本文の主張の変更なし。（2026年11月18日追記）<br>第1章「AIは何を広げたか」（発見と修正の差の新しい数字）、第7章「世界の提言での位置」（緊急対策パッケージの「保有する情報を必要な範囲に絞る」）、第10章（同パッケージの一時停止の要請。指標6は1件のまま）に本文の追記。各章の参考文献に追記 |

---

## 📑 目次

- 序章: 問い ── 公表文を並べ終えたあとに残ったもの
- **第1部　なぜ防げないのか**
  - 第1章: 速度の非対称 ── 29分と43日
  - 第2章: 「not new」と書いた三つの一次資料 ── AIが変えなかったこと
  - 第3章: 実証なき制度化 ── 「緩和で代替してよい」が法になった経緯
- **第2部　世界の提言の地図**
  - 第4章: 合意 ── 8種類の発行元が一致した提言は、すべてAI以前の対策
  - 第5章: 対立 ── 速く直せ vs 直せない前提で動け
  - 第6章: 空白 ── 効果測定ゼロ、データ最小化13件
- **第3部　会社が決められる三つ**
  - 第7章: 持たない ── 侵入の成否と無関係に、被害を減らせる唯一の手段
  - 第8章: 気づく ── ログの保持期間を、誰が決めているか
  - 第9章: 伝える ── 何件に知らせるかを、誰が決めているか
- **第4部　会社の中で通す**
  - 第10章: 能動的に止める判断 ── 誰が、いつ、決めているか
  - 第11章: 委託先と「契約がない」現実 ── 決めたことは、契約のどこに書かれているか
  - 第12章: 保険・稟議・取締役会 ── 決めたことは、どこで通るか
- 終章: 次の版で数え直すこと
- 付録A: 方法 ── どう集め、どう確かめ、どう数えたか
- 付録B: 検証記録 ── 確認できた数字、できなかった数字

---

## 🔗 Related Projects

本書は、以下のOSSプロジェクトと相互に接続されている。

| プロジェクト | 概要 | リンク |
| --- | --- | --- |
| **The AI Strategist**               | AIストラテジストという職業を定義し、BTC交差点で戦うための実践的フレームワーク    | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)              |
| **Depth & Velocity**                | 生成AI時代の新規事業開発方法論                             | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity)             |
| **The Silence of Intelligence**     | Anthropic CEO ダリオ・アモディの思想を体系化。産業構造の解剖シリーズ第2弾 | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence)    |
| **The Anatomy of Anthropic**        | Anthropicの戦略・製品・研究・安全性を包括的に解剖                | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic)       |
| **The Palantir Impact**             | Palantir Foundryのオントロジー戦略を解剖。産業構造の解剖シリーズ第1弾  | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy)     |
| **What They Won't Teach You**       | AIに有利な世代が教えない、AIの使い方と"思考のOS"                 | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you)       |
| **The Edge of Intelligence**        | AIがあなたのデバイスで動く時代：クラウドの終わりと、エッジの始まり           | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)           |
| **The Redesign of Design Strategy** | デザイン戦略の再定義。IDEO崩壊の構造分析を含む                    | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)  |
| **The Orchestrator**                | AI時代に最も希少な人材像「オーケストレーター」を世界で初めて定義            | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned**         | AI時代の広告の未来を、7社の戦略と構造分析から描くOSS書籍              | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)         |
| **The AI Organization**             | AI導入が失敗する本質は技術ではなく組織にある。AI時代の組織論      | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization)  |
| **The Structural Shift from SaaS**  | SaaSからService-as-a-Softwareへの構造的転換。Next SaaS ビジネスモデル。      | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model)  |
| **The 10:80:10 Principle**          | 人とAIの共創黄金比「10:80:10」の法則——AI時代の思考のOS。      | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)  |
| **A Trillion Dollars and a Firebomb** | 1兆ドルと火炎瓶。AI時代の同時加速する現実。 | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb)  |
| **The End of the Attention Economy** | アテンション・エコノミーの終わり。次世代SNSの在り方とは？ | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic** | Anthropicの1兆ドル到達の構造解剖。 | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic)  |
| **The Agentic Commerce Economy** | AIエージェントが購買を代行する時代、広告モデルの構造的変化。 | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)  |
| **Will ai break the planet** | 数十兆円のインフラ投資と、地球温暖化の「不可逆ライン」。 | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)  |
| **The-forward-deployed-shift** | 成果実装 ── FDEが示す、AIで「作る」が終わった世界の価値のありか。 | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)  |
| **Frontier-Grade Open Weights** | フロンティア級のオープンウェイトモデルは、開かれたのか。 | [GitHub](https://github.com/Leading-AI-IO/frontier-grade-open-weights)  |
| **Earned-ai-model-optionality** | AIモデルは選べる。選べるのは、選べるようにした企業だけだ。 | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)  |
| **Us-china-ai-competition** | 米中AI競争の多層構造 ── 決めているのは、強さではなく条件である。 | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The China AI Registry** | あなたが名前を言える5つの中国AIモデルは、中国が数えているものの1%に満たない。 | [GitHub](https://github.com/Leading-AI-IO/the-china-ai-registry)  |
| **The AI Forecast Registry** | AI未来予測の名簿 —— AIの未来をめぐる予測を、決着の前に刻む。 | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | 2026年秋、日本の企業・組織を襲った個人情報漏えいの波 ── 事実台帳から分かる客観的分析結果。 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **User Interface in the AI Era** | AI時代のユーザーインターフェース ── 人とAIの関係性を再定義する | [GitHub](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)  |
| **Which Jobs Disappear First in the AI Era** | AI時代に仕事が消える順番 ── AIと雇用の変化を、事実から読む | [GitHub](https://github.com/Leading-AI-IO/which-jobs-disappear-first-in-the-ai-era)  |

---

## 👤 著者

**Satoshi Yamauchi** (山内 怜史)

* **AI Strategist & Business Designer at Sun Asterisk Inc.**
* **Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/)**
* 15年以上にわたりBusiness・Technology・Creativeの3領域を越境。フューチャーアーキテクトでITコンサルタントとして40案件のPL/PMを推進後、リクルートで事業戦略・新規事業開発に従事。Sun Asteriskでビジネスデザイナー兼AIストラテジストとして、新規事業×生成AIの方法論「Depth & Velocity」を体系化。
* This project is part of the research by Leading.AI.
* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)
* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 🤝 Contributing

**本書は Pull Request を受け付けない。** 台帳に書くのは著者一人であり、これは本書の設計の一部である。一次資料を開いた者だけが階層を付け、提言の文言を本文の語に差し替える、という規律は、書き手が増えるほど揺れる。揺れた台帳は、検証に使えない。

Issues は歓迎する。受け付けるのは次の二種である。

**① 誤りの指摘。** 提言の文言が一次資料と一致しない。階層（T1〜T3）や種類（K1〜K9）の判定が一次資料の記述と合っていない。日付が違う。URLが到達しない。本文の件数が台帳と合わない。著者は一次資料に照らして確認し、誤りであれば訂正を追記する。**元の行は消さない。** 指摘した方の名は、台帳の該当行または付録Bに記す。

**② 一次資料の所在。** 本書が集計の外に置いているT3の39行について、一次資料の本文に到達できるURLをご存知の方からの情報提供を歓迎する。著者が開き、文言を確かめたうえでT1またはT2に格上げする。**基準を満たす行は例外なく数える。**

「この対策は効く」「効かない」という判定を含むIssueは、効果を測った一次資料の所在が添えられている場合に、その部分を受け付ける。本書は、一次資料にある記述だけを記録する。

とくに、第1版の時点で著者が確かめきれていない以下（付録A-7）について、情報提供を歓迎する。

- CISA BOD 26-04の指令本文（現在はCISAの告知、FedRAMPの一次資料、第三者の解説に依拠）
- Mandiant M-Trends 2026 報告書本体（現在は発表記事に依拠）
- EU NIS2 第23条の本文のEUR-Lex上の所在（第1版は前文102のみEUR-Lexで確認）
- 日本の個人の有識者の、本人名義の一次資料（寄稿・講演録・議会証言）

---

## 📝 License

本書は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) の下で公開されている。出典を明記すれば、自由に引用・転載・改変できる。

Copyright (c) 2026 Leading.AI
