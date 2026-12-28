# Frontier-Grade Open Weights

**フロンティア級のオープンウェイトモデルは、開かれたのか / They Matched the Frontier. But No One Can Hold Them.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--28-brightgreen)](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases)

<p align="left">
  <img src="./assets/ogp_design.png" width="90%">
</p>

*Read this in other languages: [English](README_en.md)*

---

> **定義｜What is Frontier-Grade Open Weights**
>
> **本書とは**、山内怜史（Satoshi Yamauchi）による、2026年7月にMoonshot AI
> が発表した2.8兆パラメータのオープンウェイトモデル「Kimi K3」——発表時点
> で独立評価機関からは「重み未公開」「ライセンス：プロプライエタリ」と
> 記録されていた——を起点に、「特権的なオープン（Privileged Open）」と
> いう状態を定義した構造分析である。重みが公開されても、64基以上の
> アクセラレータ・閾値条項つきのライセンス・証明されていない蒸留告発・
> 見えない審査という複数の壁が、実質的な到達を阻んでいることを示す。
> 終章の言葉：「移動したのは、モデルの所有権ではない。希少性の在処である。」
>
> **This book** is a structural analysis by Satoshi Yamauchi examining
> Moonshot AI's Kimi K3 (2.8T parameters), which independent evaluators
> listed as "weights not publicly available" on announcement day, coining
> the term "Privileged Open" for a state where weights are nominally open
> but physical, legal, evidentiary, and regulatory barriers prevent real
> access.
>
> *著者・全書籍一覧 / Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 概要

2026年7月17日、中国のMoonshot AIは、2.8兆パラメータの「Kimi K3」を発表した。独立評価では世界の最先端モデルに迫り、フロントエンド・コーディングでは首位に立った。市場はこれを、オープンウェイトがフロンティアへ到達した瞬間として受け止めた。だが発表時点で、その重みはまだ公開されていなかった。
> **本書は、この「公開前の10日間」に書かれている。** 重みは予告どおり2026年7月27日にMXFP4形式（1.56TB）で公開され、ライセンス（Kimi K3 License）も同時に開示された。本書が予測として置いた三点——重みサイズ、64アクセラレータ要件の残存、閾値条項の存在——はいずれも成立した。事後検証は第3章・第4章の追記に記録している。

本書が捉えるのは、単純な「オープン対クローズド」の競争ではない。重みが公開されても、2.8兆パラメータを保持し、64基以上のアクセラレータで動かし、独立検証し、商用利用できる主体は限られる。**公開されているが、到達できない。** 本書はこの状態を、**「特権的なオープン（Privileged Open）」**と名づける。

本書は、オープンウェイトとクローズドモデルの性能差、自己申告ベンチマークと独立測定の境界、巨大モデルを阻む物理・制度・証拠・規制の壁、AIラボの収益構造、蒸留をめぐる未検証の告発、米中欧の政策、そして中国製オープンモデルへ移動する開発者エコシステムを、一次資料と独立データから構造的に検証する。

中心命題は一つである。**移動したのは、モデルの所有権ではない。希少性の在処である。** 賢さがコモディティ化するほど、企業固有の業務文脈、一次情報、運用能力、検証する判断力が希少になる。本書は、フロンティアが開かれながら、なお「オープン」にはなっていない世界で、何が価値を持ち、誰が勝つのかを問うOSS書籍である。

> **追記（2026年8月17日）｜規模という前提に、留保がついた。**
> 2026年8月14日、Z.aiがGLM-5.3を発表した。公式の開発者ドキュメントは、このモデルのプログラミングとエージェント能力を「Claude Fable 5と同等である」と位置づけている。ベースモデルはGLM-5.2と同一で、約744B——**Kimi K3の2.8兆パラメータの、およそ4分の1である。** 本書が暗黙に置いていた前提「フロンティア級の性能には、フロンティア級の質量が要る」は、ここで一度、留保が必要になった。ただし重みは公開されておらず、ライセンス条文も存在しない。物理の壁が下がったのかどうかは、まだ誰も測れない。さらにKimi K3が「公開したうえで条文で縛った」のに対し、GLM-5.3は「条文を出す前に、公開そのものを時間で区切っている」——**特権的なオープンの、第二形態**である。検証は第3章・第4章の追記2に記録している。

> **追記（2026年10月18日）｜第二形態は、2週間で第一形態に戻った。**
> 2026年8月27日〜28日、Z.aiはGLM-5.3の重み（753B・756GB）をHugging Faceで公開し、条文「GLM-5.3 License」を同時に開示した。MITではない。Model as a Service運営者で合算収入が100億ドルを超える場合、商用利用の前にZ.AIの安全審査を要する——**時間の壁は解け、審査は条文へ移った。** 独立測定（Artificial Analysis Intelligence Index v4.3.2）では、GLM-5.3が45、Kimi K3が44。4分の1の規模が、1点差で並んだ。一方、DeepSeekはV4.1 Flash（9月10日・552B）とV4.1-Flash-1017（10月17日）をMITライセンスで公開した。閾値条項はない。**「中国製オープンウェイト」は、一つの条件では語れない。** 検証は第3章・第4章の追記3に記録している。Moonshotの香港上場申請の報道（Reuters・9月3日）は、第8章の追記2に[報道]として記した。

> **追記（2026年10月19日）｜米国のオープンウェイトが、列に戻ってきた。条文は、Kimi K3と同じ線を引いた。**
> 2026年10月15日、MetaはMuse Spark Open（816B・アクティブ42B）の重みをHugging Faceで公開した。独立測定（Artificial Analysis Intelligence Index v4.3.2）では39。本書が米国側の根拠にしたgpt-oss-120b（12）とLlama 4 Maverick（9）を大きく上回り、中国製の最高値（GLM-5.3の45）との差は6点になった。条文「Muse Model License」はMAU条項をやめ、Model as a Serviceで本人と関連会社の総収入が連続12ヶ月で2,000万ドルを超える場合に、Metaとの別途の書面契約を求める——**Kimi K3 Licenseと同じ額・同じ期間である。** 配布されたBF16の重みは約1.64TB。Metaは「Mac Studio 2台のデスクトップで動く」と書いたが、2台の統合メモリは合計1TBで、どの精度で載せるのかは書かれていない。**特権的なオープンは、国の属性ではない。** 検証は第1章の追記2、第3章・第4章の追記4に記録している。

> **追記（2026年12月5日）｜物差しが変わると、距離は4倍になった。最上位の扉の重さは、変わらなかった。**
> 2026年10月27日、Artificial AnalysisはIntelligence Indexをv5に改定した。非公開の評価の比重は約60%になり、同社の発表で、クローズドとオープンウェイトの首位どうしの差は**3点から12点に広がった。** GLM-5.3は45から32に、Muse Spark Openは39から25に下がり、**本書の起点だったKimi K3は、現行の版で数字を持たない。** 12月5日時点（v5.0.2）では、首位のClaude Fable 5.2が65、オープンウェイトの首位Kimi K3.1 Pro（11月4日に重みを公開）が47で、差は18点である。Kimi K3.1 Proの配布容量はKimi K3と同じ1.56TBで、**条文は名称を除いて一字一句同じ**だった。12月1日、AmazonはAmazon Ergo（1.1T・626GB）を公開し、38で米国製オープンウェイトの首位に立った。その条文も、Model as a Serviceの総収入2,000万ドル（連続12ヶ月）で別途契約を求める——**同じ線を引く三つ目の条文である。** 一方、GLM-5.4とMiniMax M4は「安全性の確認後」として重みを出さずに公開され、**時間の壁が戻ってきた。** 蒸留では米政府3機関とAnthropicの告発が加わったが、第三者の検証はまだない。米国の枠組みは7ページで完成したと報じられたが全面非開示とされ、国家の規制は計算資源と調達に向かい始めた。検証は第1章・第2章・第3章・第4章・第6章・第7章・第8章の追記に記録している。

> **追記（2026年12月27日）｜扉は一段下で軽くなり、扉の前に立つ者は増えた。**
> 12月、DeepSeek V4.1 Flash 1214（MIT）、Mistral 5 Flash、GLM-5.4が重みを公開した。Mistral 5 Flashの配布容量は約258GBで、首位のKimi K3.1 Pro（1.56TB）の約6分の1。必要なハードウェアは、開発元の記載で**H100が8基**である。独立測定（Artificial Analysis Intelligence Index v5.1.1）では、Kimi K3.1 Proの43に対し、DeepSeekが40、GLM-5.4とMistral 5 Flashが37で並んだ。クローズドの首位は65で、差は22点である。条文も動いた。GLM-5.4 Licenseの安全審査の閾値は、**最初の登録から約4時間後に、100億ドルから10億ドルへ書き換えられた。** Mistral 5の条文は、モデルを他社に提供する事業者に、収入の額を問わず契約を求める。米議会では、蒸留をした企業とモデルの名前を公開リストに載せる法案（S. 6088）が両院を通過し、**重みのダウンロードに本人確認を求める法案（TRACE Act）**が提出された。検証は第1章〜第8章の追記に記録している。

---

## 📄 ドキュメント

| ファイル | 言語 | 内容 |
| --- | --- | --- |
| [frontier-grade-open-weights_JP.md](./docs/jp/frontier-grade-open-weights_JP.md) | 🇯🇵 日本語 | 本文（日本語版） |
| [frontier-grade-open-weights_EN.md](./docs/en/frontier-grade-open-weights_EN.md) | 🇺🇸 English | 本文（英語版） |

---

## 🔄 更新履歴

本書は**定点観測型**のOSS書籍である。対象が現在進行で動いているため、事実が動くたびに追記し、**以前の記述が当たったか外れたかを版として記録する。**

| 版 | 日付 | 内容 |
| --- | --- | --- |
| [**v1.9**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.9) | 2026-12-28 | 本文の表現と書式を、読み物として読めるように全章で書き換え（日本語版・英語版）。結論・数字・図表・参考文献・追記の日付は変更なし |
| [**v1.8**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.8) | 2026-12-27 | Intelligence Index v5.1、ノートPCに載るモデルとの距離（Epoch AI）、DeepSeek V4.1 Flash 1214・Mistral 5 Flash・GLM-5.4の重み公開、GLM-5.4 Licenseの閾値の書き換え、Mistral 5の条文、Kimi K3.2 FlashとMiniMax M4の重み未公開、輸出管理近代化法案（S. 6088）、4州の提訴、TRACE Actを追記（序章・第1章〜第8章・終章） |
| [**v1.7**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.7) | 2026-12-05 | Intelligence Index v5、Kimi K3.1 Pro、Amazon Ergo、GLM-5.4・MiniMax M4の重み未公開、Anthropicと米政府の蒸留の告発、米国の審査の枠組みの非開示、BIS規則・下院報告書・Moonshot上場報道を追記（序章・第1章・第2章・第3章・第4章・第6章・第7章・第8章・終章）。llms.txtのKimi K3のアクティブパラメータを104B（約3.7%）に訂正 |
| [**v1.6**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.6) | 2026-10-19 | MetaのMuse Spark Open（重みの公開・独立測定・Muse Model License）を追記（第1章・第3章・第4章） |
| [**v1.5**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.5) | 2026-10-18 | GLM-5.3の重み公開と条文、DeepSeek V4.1 Flash、Moonshot上場申請報道を追記（序章・第3章・第4章・第8章） |
| [**v1.4**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.4) | 2026-09-25 | 議会で語られた距離、評価指標の改定、蒸留の推計、Hugging Face一次文書、採用指標を追記（序章・第1章・第2章・第6章・第7章・第8章）。第8章ATOMレポートの逆転時期を訂正 |
| [**v1.3**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.3) | 2026-08-20 | 依頼導線を削除 |
| [**v1.2**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.2) | 2026-08-17 | GLM-5.3を追記（第3章・第4章） |
| [**v1.1**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.1) | 2026-07-28 | 重み公開とライセンス条文の確定を追記（第3章・第4章） |
| [**v1.0**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.0) | 2026-07-23 | 初版公開 |

各版の詳細は [Releases](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases) を参照。

---

## 📑 目次

- **序章:** 開かれた、と誰もが言った日
- **第1章:** 6ヶ月は、3ヶ月になっていた
- **第2章:** その数字は、誰が測ったのか
- **第3章:** 1.7テラバイトの、開かれた扉
- **第4章:** ライセンスなき公開
- **第5章:** 賢さが売り物でなくなった日
- **第6章:** 蒸留という、証明されていない告発
- **第7章:** 審査には、外側がある
- **第8章:** 開放が、国家の言葉になった日
- **終章:** 特権的なオープンの、その先へ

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
| **Earned-ai-model-optionality** | AIモデルは選べる。選べるのは、選べるようにした企業だけだ。 | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)  |
| **Us-china-ai-competition** | 米中AI競争の多層構造 ── 決めているのは、強さではなく条件である。 | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The China AI Registry** | あなたが名前を言える5つの中国AIモデルは、中国が数えているものの1%に満たない。 | [GitHub](https://github.com/Leading-AI-IO/the-china-ai-registry)  |
| **The AI Forecast Registry** | AI未来予測の名簿 —— AIの未来をめぐる予測を、決着の前に刻む。 | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | 2026年秋、日本の企業・組織を襲った個人情報漏えいの波 ── 事実台帳から分かる客観的分析結果。 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | パッチの向こう側 ── AI時代のエンタープライズ・セキュリティを、世界の提言から読む。 | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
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

Issues and Pull Requests are welcome. 本書の構造分析に対するフィードバック、オープンウェイトモデル・AI評価・推論インフラ・ライセンス・AI規制・地政学に関する最新情報、一次資料の追加、誤字脱字の修正、翻訳へのContributeを歓迎します。

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
