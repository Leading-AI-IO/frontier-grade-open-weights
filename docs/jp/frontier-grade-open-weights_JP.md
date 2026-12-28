# Frontier-Grade Open Weights ── フロンティア級のオープンウェイトモデルは、開かれたのか

> **"They matched the frontier. But no one can hold them."**
> （フロンティアには、並んだ。だが、誰の手にも渡っていない）

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/frontier-grade-open-weights)

![cover](../../assets/ogp_design.png)

<br/>

---

# 序章: 開かれた、と誰もが言った日

2026年7月17日、北京。中国のAI企業、月之暗面（Moonshot AI）が、新モデル「Kimi K3」を発表した。

パラメータ数は2兆8,000億。学習済みモデルの中身を公開するオープンウェイト型としては、世界最大である。ロイターは、その性能を「アンソロピックの最先端モデル『フェイブル』に迫る」と報じた。

市場は、その日のうちに答えを出した。オープンウェイトが、フロンティアに並んだ。この一文が、数千億ドルの前提を揺さぶった。

だが、その日、もう1つの事実があった。

**重みは、公開されていなかった。**

独立評価機関のArtificial Analysisは、この時点でKimi K3を「weights not publicly available（重みは公開されていない）」と表示していた。別の独立評価機関、Vals AIにいたっては、ライセンスの種別を「Proprietary（プロプライエタリ）— contact us to get access」としていた。Moonshotが公式ブログで約束したのは、7月27日にすべての重みを公開するという予定だった。

世界最大のオープンウェイトモデルは、発表された日、まだオープンではなかった。<br/>
本書は、この10日間の空白から始まる。

## 世界最大のオープンウェイトが、フロンティアに並んだ

あの日、本当は何が起きたのか。

独立機関のArtificial Analysisが測ったKimi K3のIntelligence Indexは、57。189モデル中、4位につけた。上にはClaude Fable 5（60）やGPT-5.6 Sol（59）がいる。K3は、GPT-5.5やClaude Opus 4.8と同じ水準に並んだ。

同じく独立機関のVals AIでは、Vals Indexが74.70%（±0.96）。38モデル中、2位である。さらに、人間がブラインドで優劣を選ぶArena.aiのFrontend Code Arenaでは、Claude Fable 5を抜いて首位に立った。

（2026年9月25日追記）<br/>
この「57」と「4位」は、2026年7月18日の時点でArtificial Analysisのモデルページに出ていた値である。同社はその後Intelligence Indexを改定し、過去の値も新しい版で計算し直している。そのため、同じページはいま、Kimi K3（max）を**44**と表示している（第2章の追記に記した）。<br/>
また、同社が7月17日に公開した記事は、Kimi K3を「3位」としている。本書が見たページの「4位」となぜ違うのか。当時の表示をもう確認できないため、理由は分からないままだ。

ただし、ここは正確に見ておきたい。

「フェイブル5に迫る」「Opus 4.8とGPT-5.6 Solを大幅に上回る」。飛び交った言葉のうち、独立機関が測ったのは、総合指数とアリーナの順位だけだ。

Opus 4.8とGPT-5.6 Solを上回ったというのは、GPUカーネル最適化など、Moonshotが自社で行ったコーディングのベンチマークでの話である。そのMoonshot自身が、技術ブログにこう書いている。総合性能では、Claude Fable 5に及ばない、と。<br/>
「超えた」と報じられたものの中には、当の本人が「超えていない」と書いた領域まで含まれていた。

自己申告と独立測定の境目が、もっとあからさまに見える場所もある。DeepSWE Leaderboardだ。K3は67.5%で3位に載っている。そして同じページに、こう記されている。

**Verified 0 / Self-reported 9**

検証済みは、ゼロ。載っている9件は、すべて自己申告である。

なぜ、ここまで区別にこだわるのか。<br/>
こうした衝撃のさなかでは、数字が独り歩きするからだ。「中国のオープンモデルがClaudeを抜いた」。この物語は分かりやすく、広まりやすい。しかし、独立測定が示したのは「総合4位」であり、「特定の分野での首位」である。

本書は、熱狂に乗るために書いたのではない。熱狂の構造を知るために書いた。だから、最初の数字から正確でありたい。

そして正確に見ようとすると、もっと重要な事実が浮かび上がる。

**「オープンウェイトは6ヶ月遅れる」という通説は、すでに死んでいた。**

独立研究機関のEpoch AIによれば、オープンとクローズドの能力差は、2023年1月から2025年10月までの平均で3.5ヶ月（ECI差7ポイント）。2026年1月から5月28日まででは、平均4ヶ月（ECI差8ポイント）だった。

Kimi K3は、突然変異ではない。3年かけて詰められてきた距離の、到達点である。

だが、性能が並ぶことと、それが手に渡ることは違う。2026年7月17日に起きたことを、1枚にまとめるとこうなる。

```mermaid
graph LR
    A["2026/7/17<br/>Kimi K3 発表<br/>2.8兆パラメータ<br/>オープンウェイト世界最大"] --> B["独立測定<br/>──────<br/>AA Index 57／189中4位<br/>Vals Index 74.70%／38中2位<br/>Frontend Code Arena 首位"]
    A --> C["自己申告<br/>──────<br/>DeepSWE 67.5%／3位<br/>Verified 0・Self-reported 9"]
    A --> D["重みの現在地<br/>──────<br/>weights not publicly available<br/>公開予定 2026/7/27"]
    D --> E["実行の要件<br/>──────<br/>64アクセラレータ以上を推奨<br/>BF16なら約5.6TB"]
    B --> F{"特権的なオープン<br/>──────<br/>並んだ。だが、渡っていない"}
    C --> F
    E --> F
    F --> G["現実の利用形態<br/>──────<br/>ホスト型API<br/>$3 / M in・$15 / M out"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style D fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

独立測定が届いた領域は明るい。自己申告と物理的な制約は、暗いまま残っている。そして、すべての線が1点に集まる。

発表された日、世界最大のオープンウェイトモデルに触れる現実的な入口は、月之暗面のAPIしかなかった。

## 本書が論じる「特権的なオープン」とは何か

フロンティアに並んだそのモデルを、あなたは動かせるだろうか。

Moonshotは公式ブログで、64アクセラレータ以上のスーパーノード構成での展開を勧めている。推論の効率は、大きな高帯域通信ドメインがあってこそ高まるからだ。

重みの大きさも並ではない。総パラメータ数から計算すると、2.8兆パラメータの重みは、BF16なら約5.6TB。INT8でも約2.8TB、INT4でも約1.4TBになる。

**ダウンロードできることと、動かせることは、別なのだ。**

大半のユーザーに残された現実的な選択肢は、ホスト型API、つまり月之暗面に料金を払うことだけである。100万トークンあたり、入力3ドル、出力15ドル。オープンウェイトモデルが、有料APIとして売られている。

この状態を、本書は一語で呼ぶ。「**特権的なオープン（Privileged Open）**」である。

重みが公開されるという意味では、確かに開かれている。だが、それを持ち、動かし、作り変える力は、一部の主体に集中したままだ。<br/>
誰も独占していない。それなのに、誰もが使えるわけではない。公開は事実であり、到達は虚構である。

「オープンウェイト」という言葉がすでにあるのに、なぜ別の名前をつけるのか。<br/>
「オープンか、クローズドか」の二択で語っているかぎり、何が本当に動いたのかを、いつまでも見誤るからだ。

動いたのは、モデルの所有権ではない。**希少なものの在りか**である。

賢さは、もう希少ではない。では、いま何が希少なのか。<br/>
本書のすべては、この問いに詰まっている。

| | 通説としての「オープン化」 | 特権的なオープン（本書の観測） |
|---|---|---|
| 重みの公開 | 公開＝誰でも入手できる | 公開は予定。入手と実行は別問題 |
| 実行環境 | ローカルで動く | 64アクセラレータ級のスーパーノード推奨 |
| 実質的な利用形態 | セルフホスト | ホスト型API（$3/$15）への課金 |
| 検証可能性 | 誰でも再現できる | 重み公開まで独立検証は不能 |
| ライセンス | オープンソース同等 | K3の正式条文は未確認 |
| 帰結 | 知能の民主化 | 知能の再集中 |

※この表は、2026年7月18日時点の観測である。重みは7月27日に公開され、ライセンス条文（Kimi K3 License）も同時に開示された。動かすための要件は変わっていない。第3章・第4章の追記を参照。

（2026年10月18日追記）<br/>
表の右列は、Kimi K3の観測である。その後、GLM-5.3（2026年8月27日〜28日公開・753B・GLM-5.3 License）とDeepSeek V4.1 Flash（2026年9月10日公開・552B・MIT License）が重みを公開した。条文と容量の組み合わせは、もう1つではない。第3章追記3・第4章追記3を参照。

（2026年12月5日追記）<br/>
Kimi K3.1 Pro（2026年11月4日公開・2.8T・1.56TB・Kimi K3.1-Pro License）とAmazon Ergo（2026年12月1日公開・1.1T・626GB・Amazon Ergo Open-Weights License）も、重みを公開した。第3章追記5・第4章追記5を参照。

（2026年12月27日追記）<br/>
さらに、Mistral 5 Flash（2026年12月17日公開・422B・約258GB・Mistral 5 Ecosystem Open-Weight License）とGLM-5.4（2026年12月23日に重みを公開・754B・約780GB・GLM-5.4 License）が加わった。第3章追記6・第4章追記6を参照。

## 本書の読者と地図

本書は、次の3者に向けて書いた。

* 第一に、**「中国のオープンモデルが来た。うちの戦略は変えるべきか」と問われている経営層・AI戦略責任者**。<br/>
変えるべき部分と、変えなくていい部分がある。データは、その線をはっきりと示している。

* 第二に、**AIラボという産業の行方に、資本や職業人生を張っている投資家・事業開発者・エンジニア**。<br/>
「プロプライエタリは崩壊する」も「何も変わらない」も、データは支持していない。

* 第三に、**AIの規制と地政学を、報道の見出しではなく構造としてつかみたい人**。<br/>
米国のフロンティアは、公開の前に事実上の審査を通る。そして審査には、外側がある。

第1章では、距離が縮み、やがて安定したという事実を押さえる。第2章では、それを誰が測ったのかを問い、測定そのものの壁に突き当たる。<br/>
公開されてもなお手に渡らないのは、なぜか。その理由を、第3章は**物理の壁**に、第4章は**制度の壁**に見いだす。<br/>
賢さが希少でなくなったいま、AIラボは何を売っているのか。第5章は、収益の一次データからその答えに迫る。第6章では、最大の争点である蒸留が、**証拠の壁**に阻まれていることを明らかにする。<br/>
そして第7章で**審査の壁**の外側へ出て、第8章で、開放が**国家の壁**を越える言葉になった日にたどり着く。

壁は、物質から言説へ、個人から国家へと広がっていく。それでも、どの層でも同じ景色が繰り返される。

**フロンティアは、開かれた。だが「オープン」にはなっていない。**

この2つが同時に真である世界で、何が希少で、誰が勝つのか。一次データと構造から、順に解き明かしていこう。

### 参考文献

1. ロイター「中国ＡＩの月之暗面が新モデル発表、『フェイブル』に迫る性能」（2026年7月17日）
2. Moonshot AI「Kimi K3 Tech Blog: Open Frontier Intelligence」（2026年7月16日）
   <https://www.kimi.com/blog/kimi-k3>
3. Artificial Analysis「Kimi K3 – Intelligence, Performance & Price Analysis」（weights not publicly available）
   <https://artificialanalysis.ai/models/kimi-k3>
4. Vals AI「Kimi K3」（Vals Index 74.70% ±0.96／38モデル中2位／License type: Proprietary）
   <https://www.vals.ai/models/kimi_kimi-k3>
5. LLM Stats「DeepSWE Leaderboard」（K3 67.5%・3位／Verified 0・Self-reported 9）
   <https://llm-stats.com/benchmarks/deepswe>
6. Epoch AI「Open-weight models lag state-of-the-art by around 3 months on average」（2025年10月30日）
   <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models>
7. Epoch AI「Open models lag state-of-the-art closed models by 4 months」（2026年5月29日）
   <https://epoch.ai/data-insights/open-closed-eci-gap>

（2026年9月25日追記）<br/>
8. Artificial Analysis「Kimi K3 achieves #3 in the Artificial Analysis Intelligence Index, comparable to Opus 4.8 and GPT-5.5」（2026年7月17日・Intelligence Index 57／順位は「#3」と表記）
   <https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5>

<br/>

---

# 第1章: 6ヶ月は、3ヶ月になっていた

「オープンウェイトはフロンティアに追いついた」。2026年7月、この一文が世界を駆けた。

だが、追いついたというのなら、それまでどれだけ離れていたのか。

多くの人は「半年」と答える。オープンウェイトモデルは、プロプライエタリのフロンティアに約6ヶ月遅れる。業界の決まり文句である。<br/>
では、その6ヶ月は、誰が測ったのか。

## 通説の出所を、誰も知らない

この数字の出どころをたどってみた。広く流通し、記事に引用され、投資判断の前提にまでなっている数字である。ところが、いくら調べても、「6ヶ月」を厳密な方法で測った独立研究には行き着かなかった。

一方で、測っている機関は存在する。そして、彼らの数字は6ヶ月ではない。

独立研究機関のEpoch AIは、Epoch Capabilities Index（ECI）を使って、オープンとクローズドの能力差を測り続けている。2025年10月30日に公表された値は、こうだ。

**2023年1月から2025年10月までの平均ラグは3.5ヶ月、ECI差は7ポイント。**

2026年5月29日の更新では、こうなった。

**2026年1月1日から5月28日までの平均ラグは4ヶ月、ECI差は8ポイント。**

より厳しい基準を採れば、6ヶ月になる。つまり、通説の「6ヶ月」は、最も保守的に見積もったときの上限だった。実測の中心は、3〜4ヶ月にある。

**Kimi K3が現れる前から、距離はとうに縮んでいたのだ。**

## 同じ現象を測って、答えが倍ちがう

話はここで終わらない。測る機関によって、答えが倍もちがうのである。

英国のAI Security Institute（AISI）は、2026年7月のFrontier AI Trends Reportに、2つの答えを並べた。Artificial AnalysisのIntelligence Indexを基準にすれば、4ヶ月。METRのtime-horizon tasksを基準にすれば、8ヶ月。

どちらも独立機関である。どちらも真剣に測っている。それでも、**何を能力と呼ぶかで、答えは倍ちがう。**

スタンフォードHAIのAI Index 2025は、別の角度から差をとらえた。Chatbot Arenaでのオープンとクローズドの差は、2024年1月の8.04%から、2025年2月には1.70%まで縮んだ。こちらは時間の差ではなく、スコアの差である。

3つの独立機関が、3つの指標で測り、3つの数字を出した。だが、向きだけはそろっている。**差は、年単位ではなく、数ヶ月単位にまで縮んだ。**

```mermaid
graph LR
    A["通説<br/>──────<br/>オープンは6ヶ月遅れる<br/>一次的出所は特定できず"] -.->|"実測が置き換える"| B{"独立測定の中心値<br/>──────<br/>3〜4ヶ月"}
    C["Epoch AI／ECI<br/>2023.1–2025.10<br/>平均3.5ヶ月・7pt差"] --> B
    D["Epoch AI／ECI<br/>2026.1–2026.5<br/>平均4ヶ月・8pt差"] --> B
    E["AISI／AA Index基準<br/>4ヶ月"] --> B
    F["AISI／METR基準<br/>8ヶ月"] --> B
    G["Stanford HAI／Arena<br/>8.04%→1.70%<br/>（時間でなくスコア差）"] --> B

    style A fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style B fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## Kimi K3は、列の中の一つにすぎない

距離が縮んだのは、K3が特別だったからではない。2026年の前半には、フロンティア級を名乗るオープンウェイトが列をなしていた。

* **DeepSeek V4 Pro**：1.6兆パラメータ／49Bアクティブ／100万トークン（2026年4月）
* **美団（Meituan）LongCat 2.0**：1.6兆パラメータ／平均48Bアクティブ／100万トークン（2026年6月30日）。学習から推論まで、全工程を国産の計算クラスタでやり遂げたと公式に発表した
* **MiniMax M3**：100万トークン・ネイティブマルチモーダル。「3つのフロンティア能力を持つ最初のオープンウェイトモデル」と自称する
* **GLM-5.2**：Terminal-Bench 2.1で81.0、SWE-bench Proで62.1

その列の先頭に、2.8兆パラメータのKimi K3が立った。

アーキテクチャは、Stable LatentMoE。896のエキスパートのうち、働くのは16だけという、極端な疎性を持つ。総パラメータ2.8兆に対して、アクティブは104B、約3.7%にすぎない。巨大な知識量と推論の効率を、疎性によって両立させた設計である。

では、米国のオープンウェイトはどうか。<br/>
OpenAIのgpt-oss-120bは、Apache 2.0という真に寛容なライセンスで公開されている。しかし、117Bパラメータ（5.1Bアクティブ）で、Artificial AnalysisのIntelligence Indexは24。MetaのLlama 4 Maverickは、402B／17Bアクティブ、100万トークンで、Indexは14である。

Kimi K3は57、Fable 5は60、GPT-5.6 Solは59。並べてみれば、風景は明白だ。

**米国に、オープンウェイトがないのではない。米国のオープンウェイトが、フロンティア級の主役ではなくなったのだ。**

## 距離は縮み、そして安定した

ここまでの事実は、一文に収まる。

**オープンとクローズドの距離は、3年かけて縮み、そして数ヶ月という水準で安定した。**

Kimi K3がフロンティアに届いたことは、驚きではない。本当に驚くべきは、**誰も正確な距離を知らないまま、6ヶ月という数字で議論していた**ことである。測ってみれば、距離は通説より短かった。

だが、ここで満足してはいけない。

Epoch AIも、AISIも、スタンフォードHAIも、独立して測っている。では、Kimi K3そのものについて飛び交っている数字は、誰が測ったのか。<br/>
次章では、その問いに向き合う。

## 追記（2026年9月25日）: 議会で語られた距離

（2026年9月25日追記）<br/>
2026年9月、InterconnectsのNathan Lambertが、米議会の議員とスタッフを前に、オープンモデルの現状を語った。その準備原稿が公開されている。

Lambertの推計では、米国のクローズドなフロンティアに対して、中国のオープンウェイトモデルは**約2〜5ヶ月**、米国のオープンウェイトモデルは**約6〜9ヶ月**遅れている。差が最も小さいのは、エージェント型のコーディングのように需要がはっきりした領域だ。物理学や生物学のような開かれた科学の課題では、差は大きいという。

これは一研究者の推計であって、Epoch AIのような継続測定ではない。それでも、「距離は数ヶ月という水準で安定した」という本章の見立てと重なる。

そして、この推計はもう1つの事実を照らし出す。<br/>
**フロンティアに近いオープンウェイトは中国製であり、米国製は、そこからさらに数ヶ月遠い。**

## 追記2（2026年10月19日）: 米国のオープンウェイトが、列に戻ってきた

（2026年10月19日追記）<br/>
「米国のオープンウェイトが、フロンティア級の主役ではなくなった」。本章でそう書いたとき、根拠にしたのはgpt-oss-120bのIndex 24と、Llama 4 MaverickのIndex 14だった。いずれも2026年7月時点、v4.1の値である。

それから3ヶ月後の10月15日、MetaがMuse Spark Openの重みをHugging Faceで公開した。Metaは公式ブログで、「これまでで最も高性能な米国のオープンウェイトモデル（the most capable US open-weight model to date）」とうたっている。公式モデルカードによれば、総パラメータは816B、アクティブは42B。コンテキストは100万トークンで、ネイティブのマルチモーダルである。

同じ物差し、Artificial Analysis Intelligence Index v4.3.2で並べ直してみよう。

| | 開発元 | Intelligence Index（v4.3.2） |
|---|---|---|
| GLM-5.3（max） | Z.ai（中国） | 45 |
| Kimi K3（max） | Moonshot AI（中国） | 44 |
| **Muse Spark Open（Xhigh）** | **Meta（米国）** | **39** |
| DeepSeek V4.1 Flash（max） | DeepSeek（中国） | 39 |
| gpt-oss-120b（High） | OpenAI（米国） | 12 |
| Llama 4 Maverick | Meta（米国） | 9 |

本章が米国側の根拠にした2モデルは、現行の版では12と9にとどまる。そこへ、39のMuse Spark Openが現れた。gpt-oss-120bとGLM-5.3の差は33点。それが、中国製の最高値であるGLM-5.3の45まで、**6点**に迫ったのだ。

Lambertは10月17日、米国製と中国製の最良のオープンウェイトの差は「多くの点で、およそ半分に縮んだ（reduced roughly by half）」と書いた。ただし、これは研究者の評価であり、測定ではない。ここで事実として扱うのは、上の表の数値だけである。

距離が数ヶ月で安定したという見立ては、変わらない。変わったのは、米国製が遠くにいるという、もう1つの事実のほうだ。

**米国のオープンウェイトは、まだ主役ではない。だが、列に戻ってきた。**

もっとも、性能が並ぶことと、手に渡ることは違う。Muse Spark Openを動かす要件は第3章の追記4に、使ってよい条件は第4章の追記4に記した。

※Muse Spark Openの39は、Metaの公式モデルカードにも記載がある。ここでは、Artificial Analysisのモデルページの表示（2026年10月19日閲覧）で確認した値を用いた。gpt-oss-120bとLlama 4 Maverickの現行値も、同日に同社のモデルページで確認した。GLM-5.3・Kimi K3・DeepSeek V4.1 Flashの値は、第3章の追記3（2026年10月18日閲覧）による。

## 追記3（2026年12月5日）: 物差しが変わると、距離も変わった

（2026年12月5日追記）<br/>
追記2では、Artificial Analysis Intelligence Index v4.3.2の上で、米国製と中国製の最良のオープンウェイトの差を6点と書いた。

ところが2026年10月27日、Artificial AnalysisはIntelligence Indexをv5に改定した（改定の中身は第2章の追記2に記した）。すると、クローズドとオープンウェイトの首位どうしの差は、**「3点から12点に広がった」**。同社が発表の中で、そう書いている。

しかも、オープンウェイトの首位とされたKimi K3.1 Proは、その時点でまだ重みが公開されていなかった。すでに公開されていたモデルに限れば、最高はDeepSeek V4.1 Flash 1017（max）とGLM-5.3（max）の32。首位のClaude Opus 5.5（58）とは、26点も離れていた。

2026年12月5日時点の表示（v5.0.2）では、こう並ぶ。

| | 開発元 | 重み | Intelligence Index（v5.0.2） |
|---|---|---|---|
| Claude Fable 5.2（Max） | Anthropic（米国） | 非公開 | 65 |
| **Kimi K3.1 Pro** | **Moonshot AI（中国）** | **公開（11月4日）** | **47** |
| **Amazon Ergo** | **Amazon（米国）** | **公開（12月1日）** | **38** |
| Tencent Hy4 | Tencent（中国） | 公開 | 35 |
| DeepSeek V4.1 Flash 1017（Max） | DeepSeek（中国） | 公開 | 32 |
| GLM-5.3（max） | Z.ai（中国） | 公開 | 32 |
| Inkling 2 Small | Thinking Machines（米国） | 公開 | 31 |
| Muse Spark Open（Xhigh） | Meta（米国） | 公開 | 25 |
| gpt-oss-120b（High） | OpenAI（米国） | 公開 | 4 |

クローズドの首位とオープンウェイトの首位の差は、**18点**。米国製のオープンウェイトの首位は、Muse Spark OpenからAmazon Ergoに替わり、中国製の首位との差は9点になった。ただし、追記2の「6点」はv4.3.2の値である。v5.0.2の「9点」とは比べられない。

では、「距離は数ヶ月という水準で安定した」という見立ては、崩れたのか。<br/>
この表からは、どちらとも言えない。本章が語ったのは月で測った距離であり、v5が示すのは点の差だからだ。

それでも、1つの事実は残る。モデルが変わったのではない。物差しが変わっただけで、首位どうしの差は3点から12点に開いた。本章は「同じ現象を測って、答えが倍ちがう」と書いた。v5では、倍どころか4倍だった。

Lambertは2026年10月28日、旧版はオープンウェイトを「強く持ち上げすぎていた（was flattering the open weight models too strongly）」と書いた。その同じ記事で、オープンウェイトの終わりという見方は「大きく誇張されている」とも述べている。いずれも研究者の評価であり、測定ではない。

**距離は縮んだのか、開いたのか。答えは、どの物差しを選ぶかで変わる。**<br/>
本書は、どちらの答えも採らない。採るのは、版と日付を添えた数字だけである。

※本追記の値は、Artificial Analysisのリーダーボードと各モデルページの表示（2026年12月5日閲覧）である。Kimi K3.1 Proは、v5の発表時（重み公開前）に46、現行のv5.0.2で47と表示されている。Kimi K3のモデルページは、現行の版でIntelligence Indexを「N/A」と表示している。

## 追記4（2026年12月27日）: 点の差は開き、2位以下は詰まった

（2026年12月27日追記）<br/>
追記3で、12月5日時点の差を18点と書いた。それからわずか3週間で、モデルも物差しも動いた。

12月18日、Artificial AnalysisはIntelligence Indexをv5.1に改定した（中身は第2章の追記3に記した）。発表の時点で、オープンウェイトの首位Kimi K3.1 Proは43。全体の首位からは19点離れていた。その後、クローズドの首位はClaude Opus 5.6に替わっている。現在の表示（v5.1.1）では、こう並ぶ。

| | 開発元 | 重み | Intelligence Index（v5.1.1） |
|---|---|---|---|
| Claude Opus 5.6（Max） | Anthropic（米国） | 非公開 | 65 |
| **Kimi K3.1 Pro（Max）** | **Moonshot AI（中国）** | **公開（11月4日）** | **43** |
| DeepSeek V4.1 Flash 1214（Max） | DeepSeek（中国） | 公開（12月14日） | 40 |
| **GLM-5.4（Max）** | **Z.ai（中国）** | **公開（12月23日）** | **37** |
| **Mistral 5 Flash（Max）** | **Mistral（フランス）** | **公開（12月17日）** | **37** |
| Amazon Ergo | Amazon（米国） | 公開（12月1日） | 35 |
| Tencent Hy4 | Tencent（中国） | 公開 | 32 |
| Inkling 2 Small | Thinking Machines（米国） | 公開 | 28 |

クローズドの首位とオープンウェイトの首位の差は、**22点**になった。ただし、追記3の18点とは版が違う。「3週間で4点広がった」とは書けない。

動いたのは、首位の下である。12月に重みを公開した4つのモデルが、35から40の間に並んだ。首位との差は、3点から8点しかない。中国以外の首位も、米国のAmazon Ergoから、フランスのMistral 5 Flashに替わった。

### 手元に置けるモデルとの距離は、11ヶ月だった

2026年12月22日、Epoch AIがもう1つの距離を発表した。メモリ48GBのノートPCに載る、400億パラメータ未満のオープンウェイト。それが最先端に何ヶ月遅れているかを測ったのである。

| Epoch AIが測ったもの | 最先端からの遅れ |
|---|---|
| 最も高性能なオープンウェイト（2026年5月29日公表） | 平均4ヶ月 |
| ノートPCに載るオープンウェイト（2026年12月22日公表） | 平均11.2ヶ月（90%信頼区間 9.8〜12.2ヶ月） |

しかも、ノートPCに載るモデルとの距離は、開き続けている。同社の計算では、2024年1月に6.3ヶ月だった遅れが、2026年12月には16.2ヶ月になった。

「距離は、数ヶ月という水準で安定した」。本章のこの見立てが当てはまるのは、最も高性能なオープンウェイトである。そして第3章が示すとおり、それは個人の手元では動かない。

**手元で動くモデルに限れば、距離は数ヶ月ではなく、およそ1年。そして、広がっている。**

※二つの遅れは、同じ能力指標（ECI）を使うが、計算の方法と対象期間が違う。差の「7ヶ月」に意味を持たせることはできない。Artificial Analysisの値は、2026年12月28日朝（日本時間）に閲覧した表示である。Kimi K3.2 Flash（44）とMiniMax M4（43）は、重みが公開されていないため表に入れていない（第4章の追記6）。

### 参考文献

1. Epoch AI「Open-weight models lag state-of-the-art by around 3 months on average」（2025年10月30日・2023年1月–2025年10月の平均3.5ヶ月／ECI差7ポイント）
   <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models>
2. Epoch AI「Open models lag state-of-the-art closed models by 4 months」（2026年5月29日・2026年1月–5月28日の平均4ヶ月／ECI差8ポイント／厳格基準なら6ヶ月）
   <https://epoch.ai/data-insights/open-closed-eci-gap>
3. UK AI Security Institute「Frontier AI Trends Report」（2026年7月・AA Index基準4ヶ月／METR time-horizon基準8ヶ月）
   <https://www.aisi.gov.uk/frontier-ai-trends-report>
4. Stanford HAI「Technical Performance｜The 2025 AI Index Report」（Chatbot Arena差 2024年1月8.04%→2025年2月1.70%）
   <https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance>
5. Moonshot AI「Kimi K3 Tech Blog」（2.8兆総パラメータ／104Bアクティブ／Stable LatentMoE 896エキスパート中16／Kimi Delta Attention／100万トークン）
   <https://www.kimi.com/blog/kimi-k3>
6. DeepSeek「DeepSeek-V4-Pro」（1.6兆／49Bアクティブ／100万トークン）
   <https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro>
7. 美団技術団队「LongCat-2.0 正式发布」（2026年6月30日・1.6兆／平均48Bアクティブ／国産算力クラスタで全工程完遂）
   <https://tech.meituan.com/2026/06/30/LongCat2.0.html>
8. MiniMax「MiniMax M3」
   <https://www.minimax.io/models/text/m3>
9. zai-org「GLM-5」（Terminal-Bench 2.1 81.0／SWE-bench Pro 62.1）
   <https://github.com/zai-org/GLM-5>
10. OpenAI「Introducing gpt-oss」（Apache 2.0／117B・5.1Bアクティブ）
    <https://openai.com/index/introducing-gpt-oss/>
11. Artificial Analysis「Llama 4 Maverick」（402B・17Bアクティブ／Index 14）
    <https://artificialanalysis.ai/models/llama-4-maverick>

（2026年9月25日追記）<br/>
12. Nathan Lambert（Interconnects）「The current balance of power in open models」（2026年9月21日・米議会向け説明の準備原稿／中国製オープンウェイトとクローズドのフロンティアの差は約2〜5ヶ月、米国製オープンウェイトは約6〜9ヶ月）
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

（2026年10月19日追記）<br/>
13. Meta「Muse Spark Open」（2026年10月15日・"the most capable US open-weight model to date"／816B総パラメータ・42Bアクティブ／100万トークン）
    <https://research.meta.ai/blog/muse-spark-open>
14. Meta「meta-models/Muse-Spark-Open-816B-A42B」Hugging Face 公式モデルカード（816B total／42B active／1M tokens／ネイティブマルチモーダル／Artificial Analysis Intelligence Index 39の記載）
    <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>
15. Artificial Analysis「Muse Spark Open」「gpt-oss-120b」「Llama 4 Maverick」（Intelligence Index v4.3.2：Muse Spark Open（Xhigh）39／gpt-oss-120b（High）12／Llama 4 Maverick 9、2026年10月19日閲覧）
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/gpt-oss-120b>
    <https://artificialanalysis.ai/models/llama-4-maverick>
16. Nathan Lambert（Interconnects）「Meta shakes up the frontiers, open and closed」（2026年10月17日・米国製と中国製の最良のオープンウェイトの差は多くの点でおよそ半分に縮んだという評価）
    <https://www.interconnects.ai/p/meta-shakes-up-the-frontiers-open>

（2026年12月5日追記）<br/>
17. Artificial Analysis「Announcing Artificial Analysis Intelligence Index v5」（2026年10月27日・**"The open weights gap widens from 3 points to 12"**／Kimi K3.1 Pro（重み未公開）46／公開済みの首位はDeepSeek V4.1 Flash 1017（max）とGLM-5.3（max）の32／首位Claude Opus 5.5は58）
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5>
18. Artificial Analysis「LLM Leaderboard」「Comparison of Open Source Models」（Intelligence Index v5.0.2：Claude Fable 5.2（Max）65／Kimi K3.1 Pro 47／Amazon Ergo 38／Tencent Hy4 35／DeepSeek V4.1 Flash 1017（Max）32／Inkling 2 Small 31／Muse Spark Open（Xhigh）25／gpt-oss-120b（High）4、2026年12月5日閲覧）
    <https://artificialanalysis.ai/leaderboards/models>
    <https://artificialanalysis.ai/models/open-source>
19. Nathan Lambert（Interconnects）「Artificial Analysis v5 and the benchmarker's dilemma」（2026年10月28日・旧版はオープンウェイトを持ち上げすぎていたという評価／差が最も大きいのは科学系の評価）
    <https://www.interconnects.ai/p/artificial-analysis-v5-and-the-benchmarkers>

（2026年12月27日追記）<br/>
20. Artificial Analysis「Announcing Artificial Analysis Intelligence Index v5.1」（2026年12月18日・Kimi K3.1 Pro 43、首位と19点差（v5.0.2では18点差））
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1>
21. Artificial Analysis「LLM Leaderboard」「Comparison of Open Source Models」（Intelligence Index v5.1.1：Claude Opus 5.6（Max）65／Kimi K3.1 Pro 43／DeepSeek V4.1 Flash 1214（Max）40／GLM-5.4（Max）37／Mistral 5 Flash（Max）37／Amazon Ergo 35／Tencent Hy4 32／Inkling 2 Small 28、2026年12月28日閲覧）
    <https://artificialanalysis.ai/leaderboards/models>
    <https://artificialanalysis.ai/models/open-source>
22. Artificial Analysis「Mistral 5 Flash scores 40 on the Intelligence Index, the leading open weights model developed outside China」（2026年12月17日・v5.0.2での値）
    <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>
23. Epoch AI「Laptop-sized open models match frontier 11 months later」（2026年12月22日・400億パラメータ未満／平均11.2ヶ月、90%信頼区間9.8〜12.2ヶ月／2024年1月の6.3ヶ月から2026年12月の16.2ヶ月へ拡大）
    <https://epoch.ai/data-insights/laptop-open-models-eci-gap>

<br/>

---

# 第2章: その数字は、誰が測ったのか

Kimi K3をめぐって、いくつもの数字が世界を飛び交っている。Terminal-Bench 2.1。GPQA-Diamond。DeepSWE。GPUカーネル最適化での優位。

これらの数字は、誰が測ったのか。

答えは単純だ。**大半は、Moonshot自身である。**

## 5つの分類が、風景を変える

本書は、すべての数値と主張を5つに分けて扱う。

| 分類 | 定義 | 例 |
|---|---|---|
| **[独立一次]** | 学術論文、独立評価機関、公的機関、政府文書 | Epoch AI、Artificial Analysis、Vals AI、AISI、大統領令本文 |
| **[当事者]** | 測定対象の企業自身の発表・自己申告ベンチマーク | Moonshot公式ブログ、Anthropic公式リリース |
| **[利害関係者]** | その数字が有利に働く立場からの発信 | VC調査、投資先を持つ機関の市場推計 |
| **[報道]** | 一次資料を取材した報道機関 | ロイター、Tom's Hardware |
| **[言説]** | 一次データを伴わない意見・予測 | ブログ、アナリスト論考 |

この分類を通すと、Kimi K3の風景は一変する。

**[独立一次]で確認できたもの**は、わずか4つ。

* Artificial Analysis：Intelligence Index **57**、189モデル中**4位**。上位はFable 5が60、GPT-5.6 Solが59
* Vals AI：Vals Index **74.70%（±0.96）**、38モデル中**2位**
* Arena.ai（Frontend Code Arena）：Fable 5を上回り**首位**
* Artificial Analysis／Vals AI：**重みは未公開／ライセンスはProprietary表示**

それ以外は、ほぼすべてが **[当事者]** にとどまる。

* 2.8兆パラメータ、104Bアクティブ、896エキスパート中16アクティブ、Kimi Delta Attention
* GPUカーネル最適化ベンチマークでOpus 4.8・GPT-5.6 Solを上回るという主張
* 64アクセラレータ以上を推奨するという展開要件
* 7月27日に全重みを公開するという予定
* API価格 $3/$15（キャッシュヒット時の入力$0.30）

最も象徴的なのが、DeepSWE Leaderboardである。K3は67.5%で3位に載っている。だが、同じページにはこう書かれている。

**Verified 0 / Self-reported 9**

掲載された9件は、すべて自己申告。検証済みは、ゼロ。リーダーボードに載っていることと、検証されていることは、別なのだ。

## 当事者自身が、超えていないと書いている

ここで、興味深い逆転が起きている。

Moonshotの技術ブログは、GPUカーネル最適化などの自社ベンチマークでの優位を誇る。その一方で、総合性能ではClaude Fable 5に及ばないと、自ら認めている。

「K3がFable 5を超えた」。そう最も強く言っているのは、Moonshotではない。**報道と、その先に広がった言説である。**

独立測定も、それを裏づける。Artificial AnalysisとVals AIの数字が描くK3は、フロンティアの近くにいる、世界最強クラスのオープンウェイトである。フロンティアを凌駕した存在ではない。Frontend Code Arenaで首位に立ったのは事実だが、それはWebインターフェースの構築という、特定のタスクでの話だ。

**特定タスクでの首位を、総合での逆転と読んでしまった。**<br/>
これが、2026年7月に起きた最大の誤読である。

```mermaid
graph TD
    A["Kimi K3<br/>2026/7/16-17 発表"] --> B["[当事者]<br/>──────<br/>Moonshot 公式ブログ<br/>『総合ではFable 5に及ばない』"]
    A --> C["[独立一次]<br/>──────<br/>AA Index 57／4位<br/>Vals Index 74.70%／2位<br/>Frontend Arena 首位"]
    A --> D["[報道]<br/>──────<br/>『Fable 5に迫る』<br/>『Fable 5を上回る』"]
    D --> E["[言説]<br/>──────<br/>『中国がClaudeを抜いた』"]
    B --> F{"事実として残るもの<br/>──────<br/>世界最強クラスの<br/>オープンウェイト<br/>ただし総合4位"}
    C --> F
    E -.->|"検証を経ずに<br/>結論だけが伝播"| G["市場・投資判断・戦略"]
    F -.->|"本来ここを通るべき"| G

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## 検証不能なものを、検証したと呼ばない

もう1つ、決定的な事実がある。

独立した第三者が、自前の環境にK3の完全な重みを展開し、推論コスト、実効VRAM消費、レイテンシを厳密に測ったレポート。本書の調査では、**それが1件も見つからなかった。**

理由は単純だ。重みが、まだ配られていないからである。7月27日の公開までは、ハードウェアの層で独立検証を行うことは、物理的に不可能だった。

つまり、いま出回っているK3の実務評価は、Moonshotの自己申告か、Moonshotが運営するAPI越しの測定か、そのどちらかに頼っている。

**API越しの測定は、モデルの測定ではない。モデルと、それを提供する事業者の運用とが混ざり合ったものの測定である。**

些細な違いではない。量子化の設定、バッチング、ルーティング、キャッシュ。APIの向こう側で何が起きているのか、外からは知りようがない。重みを手にして初めて、それはモデルの測定になる。

## 測定の未成熟が、この産業の実像である

第1章では、同じ現象を測っても、機関によって倍の差が出ることを見た。本章では、リーダーボードに載っても、検証されたことにはならないと知った。そして、重みを手にして動かすという最も基礎的な検証は、まだ誰にもできていない。

**この産業は、自分が何を作ったのかを正確に測る手段を、まだ持っていないのである。**

それでも、数字は動く。投資が動き、戦略が動き、規制の議論が動く。検証できない数字が、検証されないまま前提になっていく。

だから本書は、これ以降のすべての章で分類を明示する。誰が測ったのか。その人は、その数字が大きいと得をするのか。<br/>
**この2つを問い続けることだけが、いまこの領域で貫ける誠実さである。**

次章では、その誠実さを、最も過酷な事実に向ける。仮に7月27日に重みが公開されたとして、あなたはそれを動かせるのか。

## 追記（2026年9月25日）: 物差しが、書き換わった

（2026年9月25日追記）<br/>
本章では、Kimi K3のIntelligence Indexを57と書いた。ところが2026年9月現在、Artificial Analysisの同じページは、Kimi K3（max）を**44**と表示している。

Kimi K3が弱くなったのではない。**物差しが書き換わったのだ。**

Artificial Analysisは、7月から9月にかけて、Intelligence Indexを4回も改定した。8月6日のv4.1.1では採点モデルを入れ替え、Kimi K3の値は57から60になった。9月4日のv4.2では実務型の評価（AA-Briefcase、GDP.pdf）を加え、飽和したGPQA Diamondを外した。9月7日のv4.3では、Terminal-Benchを2.1から4.0へ、τ³-BankingをAutomationBench-AAへと置き換えた。そして9月19日のv4.3.2を経て、いまの表示が44である。この間に、非公開の問題セットが占める比重は、v4.1の20%からv4.3の45%へと上がった。

下がったのは、K3だけではない。上位のスコアは、そろって下がった。v4.1で60だったFable 5はv4.3で50に、59だったGPT-5.6 Solは47になった。

**57と44は、比べられない。比べられるのは、同じ版の中での差である。**<br/>
v4.1では、Kimi K3とFable 5の差は3ポイントだった。v4.3系では、6ポイントになる。非公開の実務型タスクの比重が増えたとき、差は広がった。

しかも、Artificial Analysisは改定のたびに、過去の公表値まで新しい版で計算し直す。本書が7月に見たページは、同じURLのまま、いまは44を示している。

**表示されているのは、測った日の数字ではない。いまの物差しで測り直した数字である。**<br/>
本書が引いたArtificial Analysisの値、すなわちKimi K3の57、gpt-oss-120bの24、Llama 4 Maverickの14、cost-per-taskの比較は、すべて2026年7月時点・v4.1の値である。AISIがこの指標から算出したラグ（4ヶ月）も、その時点の版に基づいている。

同じ機関の、同じ名前の指標でも、版が変われば別の数字になる。<br/>
**だから、数字を引くときは、誰が測ったかだけでは足りない。いつ、どの版で測ったかまで書き添えなければならない。**

## 追記2（2026年12月5日）: 物差しは、もう一度書き換わった

（2026年12月5日追記）<br/>
7月から9月にかけて4回の改定。非公開の問題セットの比重は、20%から45%へ。追記1に、そう書いた。

2026年10月27日、Artificial Analysisはv5を発表した。**物差しは、もう一度書き換わった。**

改定の中身は、次のとおりである。

* **追加**：FrontierCode 2.0（Cognitionの非公開の実務コーディング評価）、Terminal-Bench-Science（端末で行う70の科学タスク）
* **置き換え**：Humanity's Last ExamをHLE-Diamondへ、CritPtを非公開40問のCritPt v2へ
* **除外**：GDPval-AA v2.1、SciCode、AA-LCR v1.1
* **重み**：知識労働・コーディング・科学・一般の4領域を、各25%で合算
* **非公開の比重**：指標の約60%が、非公開のテストセットまたは非公開の解答を使う

非公開の比重は、v4.1の20%、v4.3の45%を経て、約60%に達した。同じモデルの数字は、また動いた。

| | v4.3.2（2026年10月18〜19日閲覧） | v5.0.2（2026年12月5日閲覧） |
|---|---|---|
| GLM-5.3（max） | 45 | 32 |
| Muse Spark Open（Xhigh） | 39 | 25 |
| Kimi K3（max） | 44 | **N/A** |

Kimi K3のモデルページを開くと、「このモデルは非推奨（deprecated）」とあり、後継のKimi K3.1 Proを勧められる。Intelligence Indexの欄は「N/A」である。

序章で引いた57は、9月に44になり、いまは数字そのものが消えた。<br/>
**本書の起点だったKimi K3は、いまの物差しの上に、数字を持たない。**

v4.1からv4.3への改定で、Kimi K3とFable 5の差は3点から6点に広がった（追記1）。v5への改定では、クローズドとオープンウェイトの首位どうしの差が、同社の発表で3点から12点に広がった（第1章の追記3）。本書の記録の範囲では、非公開の比重が上がった二度の改定で、二度とも差は広がっている。

ただし、この2つの事実に因果があるかどうかは、確かめていない。同社が改定で変えたのは、非公開の比重だけではないからだ。

言えることは、変わらない。<br/>
**数字を引くときは、誰が測ったかに加えて、いつ、どの版で測ったかを書き添えなければならない。**<br/>
そして版が変われば、測られなくなるモデルも出てくる。

## 追記3（2026年12月27日）: 3週間前の表から、三つの数字が消えた

（2026年12月27日追記）<br/>
追記2に記録したのは、v5.0.2の数字だった。v5の発表からわずか52日後の2026年12月18日、Artificial Analysisはv5.1を発表した。

改定の中身は、次のとおりである。

* **置き換え**：物理の評価を、CritPt v2からFrontierPhysicsへ
* **更新**：AutomationBench-AAを1.5へ、GDP.pdfをv1.1へ
* **重み**：4領域の配分は変わらない。非公開のテストを使う評価の比重も、合計60%のまま

同社によれば、点数は平均で約3点下がった。モデルは同じである。変わったのは、試験のほうだった。

| | v5.0.2（2026年12月5日閲覧） | v5.1.1（2026年12月28日閲覧） |
|---|---|---|
| Kimi K3.1 Pro | 47 | 43 |
| MiniMax M4 | 47 | 43 |
| GLM-5.4 | 42 | 37 |
| Amazon Ergo | 38 | 35 |
| DeepSeek V4.1 Flash 1017 | 32 | 31 |
| GLM-5.3 | 32 | **N/A** |
| Muse Spark Open | 25 | **N/A** |
| gpt-oss-120b | 4 | **N/A** |

追記2では、本書の起点だったKimi K3が数字を失った。今回は、12月5日の表に載せた3つのモデルが数字を失った。そのうちMuse Spark Openは、重みの公開からまだ2ヶ月あまりしか経っていない。

実務に携わる人は、ここから1つの教訓を引き出せる。<br/>
**点数でモデルを選んだ企業は、数週間後に、その点数を確かめ直せなくなることがある。**<br/>
選んだ理由を残すなら、点数だけでは足りない。版と日付も残さなければならない。

### 参考文献

1. Artificial Analysis「Kimi K3 – Intelligence, Performance & Price Analysis」（Intelligence Index 57／weights not publicly available）
   <https://artificialanalysis.ai/models/kimi-k3>
   （2026年9月25日追記）<br/>
   2026年7月18日時点・v4.1の値。同URLは2026年9月現在、v4.3.2で計算し直した値を表示している。
   （2026年12月5日追記）<br/>
   同URLは2026年12月5日現在、Intelligence Indexを「N/A」と表示している（v5.0.2）。
2. Artificial Analysis「AI Model & API Providers Analysis」（Fable 5 = 60／GPT-5.6 Sol = 59／Kimi K3 = 57）
   <https://artificialanalysis.ai/>
   （2026年9月25日追記）<br/>
   2026年7月18日時点・v4.1の値。同URLは2026年9月現在、v4.3.2で計算し直した値を表示している。
3. Vals AI「Kimi K3」（Vals Index 74.70% ±0.96／38モデル中2位／License type: Proprietary）
   <https://www.vals.ai/models/kimi_kimi-k3>
4. LLM Stats「DeepSWE Leaderboard」（K3 67.5%・3位／**Verified 0 / Self-reported 9**）
   <https://llm-stats.com/benchmarks/deepswe>
5. Moonshot AI「Kimi K3 Tech Blog: Open Frontier Intelligence」（自社ベンチでの優位主張と、総合ではFable 5に及ばないとの自己評価）
   <https://www.kimi.com/blog/kimi-k3>
6. Tom's Hardware「China's 2.8-trillion-parameter Kimi K3 beats Claude Fable 5 in Frontend Code Arena benchmark」（2026年7月）
   <https://www.tomshardware.com/tech-industry/artificial-intelligence/moonshot-releases-2-8-trillion-parameter-kimi-k3>

（2026年9月25日追記）<br/>
7. Artificial Analysis「Kimi K3 achieves #3 in the Artificial Analysis Intelligence Index, comparable to Opus 4.8 and GPT-5.5」（2026年7月17日・Intelligence Index 57／v4.1）
   <https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5>
8. Artificial Analysis「Launching v4.1.1 of the Artificial Analysis Intelligence Index」（2026年8月6日・採点モデルとτ³-Bankingの更新／首位Opus 5は63）
   <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-1-1>
9. Artificial Analysis公式X（2026年8月18日・GLM-5.3が60で、Kimi K3（60）と同点）
   <https://x.com/ArtificialAnlys/status/2089830890709135426>
10. Artificial Analysis「Announcing Artificial Analysis Intelligence Index v4.2」（2026年9月4日・AA-BriefcaseとGDP.pdfを追加／GPQA Diamondを除外／非公開テストの比重40%＝v4.1の2倍）
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-2>
11. Artificial Analysis「Announcing the Artificial Analysis Intelligence Index v4.3」（2026年9月7日・Terminal-Bench 4.0／AutomationBench-AA／非公開テストの比重45%／Fable 5 = 50・GPT-5.6 Sol = 47）
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>

（2026年12月5日追記）<br/>
12. Artificial Analysis「Announcing Artificial Analysis Intelligence Index v5」（2026年10月27日・FrontierCode 2.0とTerminal-Bench-Scienceを追加／HLE-Diamond・CritPt v2へ置き換え／GDPval-AA v2.1・SciCode・AA-LCR v1.1を除外／4領域各25%／約60%が非公開のテストセットまたは解答）
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5>
13. Artificial Analysis「GLM-5.3」「Muse Spark Open」「Kimi K3」（Intelligence Index v5.0.2：GLM-5.3 32／Muse Spark Open 25／Kimi K3は「N/A」で非推奨の表示、2026年12月5日閲覧）
    <https://artificialanalysis.ai/models/glm-5-3>
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/kimi-k3>

（2026年12月27日追記）<br/>
14. Artificial Analysis「Announcing Artificial Analysis Intelligence Index v5.1」（2026年12月18日・CritPt v2をFrontierPhysicsへ置き換え／AutomationBench-AA 1.5／GDP.pdf v1.1／平均で約3点低下／4領域の配分は不変）
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1>
15. Artificial Analysis 各モデルページ（Intelligence Index v5.1.1：GLM-5.3・Muse Spark Open・gpt-oss-120bは「N/A」／DeepSeek V4.1 Flash 1017は31、2026年12月28日閲覧）
    <https://artificialanalysis.ai/models/glm-5-3>
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/gpt-oss-120b>
    <https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017>

<br/>

---

# 第3章: 1.7テラバイトの、開かれた扉

「オープンウェイト」という言葉には、1つの約束が込められている。誰でもダウンロードして、自分の環境で動かせる、という約束だ。

その約束は、2.8兆パラメータの前で崩れる。

## 64という数字

Moonshotの公式ブログは、**64基以上のアクセラレータで構成されるスーパーノード**での展開を勧めている。推論の効率は、大きな高帯域通信ドメインの恩恵を受けるからだという。

高性能を追い求める人のための、贅沢な推奨ではない。最低要件に近い現実である。<br/>
しかも、Moonshotは、SFT（教師ありファインチューニング）の段階から量子化（MXFP4ウェイト／MXFP8アクティベーション）を組み込んでいる。**すでに圧縮した状態で、なお64基なのだ。**

重みの大きさを、総パラメータ数から計算してみよう。BF16なら約5.6TB。INT8でも約2.8TB。INT4まで攻めても約1.4TBになる。<br/>
もちろん、これはMoonshotが公表した総パラメータ数からの推計である。MoEの全エキスパートをどう保持するか、公式がどの量子化を許すかで、必要な構成は変わる。それでも、変わらないことが1つある。

**民生用GPU1枚で動くような話ではない。**

そして2026年7月27日、重みは実際に公開された。配布形式はMXFP4。Moonshotが学習段階から組み込んでいた、あの量子化である。報じられたファイルサイズは、**1.56TB**だった。

MXFP4は、1パラメータあたり約4.25ビット（ブロックスケール込み）。2.8兆パラメータなら、約1.49TBになる。埋め込み層とビジョンエンコーダが高い精度のまま残ることを考えれば、1.56TBという実測値は計算どおりだ。本章がINT4の推計として置いた約1.4TBの、すぐ上に着地した。

## 疎性は、要求を減らさない

ここで、1つの誤解を解いておきたい。

K3が働かせるのは、896のエキスパートのうち16だけである。アクティブパラメータは104B、総数の約3.7%にすぎない。それなら軽いのではないか。そう考えるのは自然だ。

だが、疎性が減らすのは**計算量**であって、**メモリフットプリント**ではない。どのエキスパートが呼ばれるかは入力次第だから、896すべてを手元に置いておく必要がある。計算は速い。それでも、置き場所は1.4〜5.6TBのままだ。

**疎性は、推論を安くする技術であって、参入を安くする技術ではない。**

```mermaid
graph TD
    A["オープンウェイトの実行可能性<br/>──────<br/>能力が上がるほど、到達者が減る"] --> B["〜3Bクラス<br/>──────<br/>スマートフォン上で動作<br/>誰でも所有できる"]
    A --> C["〜数十Bクラス<br/>──────<br/>ワークステーション／ラップトップ<br/>個人・小規模チーム"]
    A --> D["1兆パラメータ級<br/>──────<br/>DeepSeek V4 Pro／LongCat 2.0<br/>データセンター"]
    A --> E{"2.8兆パラメータ<br/>Kimi K3<br/>──────<br/>64アクセラレータ以上<br/>BF16で約5.6TB"}
    E --> F["セルフホスト可能な主体<br/>──────<br/>潤沢な資本を持つ<br/>データセンター／クラウド事業者のみ"]
    E --> G["それ以外の全員<br/>──────<br/>Moonshot API<br/>または第三者ホスティング"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#BFD9E6,stroke:#BFD9E6,color:#0A0D10
    style C fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style G fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

## 私が書いた命題が、ここで壊れる

2026年3月1日、私は『The Edge of Intelligence』という書籍を公開した。その核に置いた命題は、こうだ。

**オンデバイスAIの限界費用はゼロである。**

自分のデバイスで無料で動くAIを前にすれば、月額20ドルのサブスクリプションは「なくても困らない贅沢」に変わる。だから消費者は、オンデバイスへ移り、もう戻らない。そう書いた。

この命題は、Nanbeige 4.1 3Bのような小型モデルでは真である。そしてKimi K3では、偽である。

限界費用がゼロになるのは、重みを自分の環境に置けたときだけだ。置けなければ、限界費用は月之暗面が決める。入力$3/M、出力$15/M。GPT-5.6 Terra級の価格帯であり、格安とは言えない。

**オープンウェイトは、一枚岩ではない。**<br/>
動かせるかどうかによって、階層に分かれている。上の階層ほど能力は高く、手の届く者は少ない。そして2026年7月、フロンティアに並んだのは**最上層**だった。民主化が進んだ層と、フロンティアに届いた層は、別の層なのだ。

自分の書いた命題は、自分で壊しておく。それが、一次情報で書く者の最低限の作法だと考えている。

## 「安い」は、どこにあるのか

価格の風景を見渡すと、別の事実も現れる。Artificial Analysisによるcost-per-taskの比較（2026年7月）は、こうだ。

| モデル | タスクあたりコスト | 分類 |
|---|---|---|
| Claude Fable 5 | **$2.75** | プロプライエタリ |
| GPT-5.6 Sol | **$1.04** | プロプライエタリ |
| **Kimi K3** | **$0.94** | オープンウェイト（予定） |
| GLM-5.2 | **$0.47** | オープン系 |
| DeepSeek V4 Pro | **$0.04** | オープンウェイト |
| Llama 4 Maverick | **$0.03** | オープン系 |

※本表の「オープンウェイト（予定）」は2026年7月18日時点の分類である。K3の重みは7月27日に公開された。

K3は、Fable 5の約3分の1で済む。だが、DeepSeek V4 Proと比べれば**23倍**である。

「オープンウェイト＝安い」ではない。**オープンウェイトの中に、フロンティア級のプレミアムが生まれている。**

これが、特権的なオープンの経済的な顔である。重みを公開すると宣言しながら、その能力への現実的なアクセスは、有料APIで売る。DeepSeekは$0.04で売り、K3は$0.94で売る。それでも、どちらも「オープンウェイト」を名乗る。同じ言葉が、23倍の価格差を覆い隠しているのだ。

## 重みが出ても、すぐには使えない

物理の壁は、公開の瞬間に消えるわけではない。**時間に姿を変えて、公開の後にも残り続ける。**

これまで、中国のオープンウェイトモデルには1つの型があった。RLの学習が終わると、数時間から、遅くとも1週間以内に重みが公開される。エコシステムは、それをどう動かすかを即座に理解した。推論エンジンへのパッチが、公開の数日前から用意されていることさえあった。

Kimi K3では、この型が成り立たない可能性が高い。

Interconnectsの対談で、Florian Brandはこう述べている。このモデルは、重みをロードするだけでB300のノードが1台必要になる。ファインチューニングできる状態に持っていくには、相当なエンジニアリングと時間がかかる、と。

Nathan Lambertは、これを時間差の問題としてとらえ直した。クローズドなラボは、こうした最適化を発表前に裏側で済ませてから世に出す。つまり、**性能差として観測される時間を、意図的に操作している。** オープンウェイトの支持者は長らく、「時間差は、クローズドモデルが利用可能になった時点からしか測れない」と主張してきた。

いま、同じ力学がオープン側にも生まれている。重みが出てから使えるようになるまでに、1ヶ月規模の隔たりが生じうるのだ。現に、Kimiの推論APIは需要に供給が追いつかず、機能不全に陥っている。モデルは公開されたのに、広まっていない。

実務に引き寄せて言えば、こうなる。

**公開日と、到達日は、別の日付である。**

その間隔を決めるのは、ライセンスでも政治でもない。モデルを動かせる設備を持っているかどうかだ。64基のアクセラレータを買える組織にとって、間隔は短い。買えない組織にとっては、事実上、無限である。

## 開かれた扉と、その重さ

7月27日、重みは公開されるかもしれない。扉は開く。誰でも入っていいと言われる。

だが、扉の向こうに待っているのは、1.4〜5.6テラバイトの質量であり、64基のアクセラレータであり、それを買える資本である。<br/>
**開放は、能力の配布を意味しない。**

物理の壁は、悪意でも陰謀でもない。ただ、そこにある。誰も止めていないのに、誰も通れない。これが、特権的なオープンの第一の顔だ。

次章では、第二の顔を見る。扉が開いたとして、**どの条件で入っていいのかを、まだ誰も知らない**のである。

## 追記（2026年7月28日）: 扉は、開いた

本章は、2026年7月18日に書いた。そして7月27日、Moonshotは予告どおり重みを公開した。

本章の予測は、何が当たり、何が外れたのか。ここに記録する。

### 当たったこと1: サイズ

配布形式はMXFP4。報じられたファイルサイズは、**1.56TB**だった。

本章が計算で置いた数字は3つ。BF16の約5.6TB、INT8の約2.8TB、INT4の約1.4TBである。実測は、INT4の推計のすぐ上に着地した。学習段階から織り込まれていた量子化が、そのまま配布サイズに表れたのだ。

### 当たったこと2: 64という数字

Moonshotの推奨構成は、重みを公開した後も変わっていない。64基以上の高帯域相互接続アクセラレータで構成される、スーパーノードである。

**重みが配られても、動かすための要件は1ビットも下がらなかった。**

### 当たったこと3: 公開日と到達日は、別の日付である

Hugging Faceの公式モデルページに表示されたダウンロード数は、**2,850**。世界最大のオープンウェイトモデルの、公開直後の数字である。

**扉は開いた。だが、通った回数は3千に届いていない。**

### 予測していなかったこと

公開の後、報道のあいだに食い違いが現れた。

ある技術メディアは、ダウンロードサイズを「約594GB」、最小構成を「8基のH100 80GB」と報じた。だが、594GBなら1パラメータあたり約1.7ビット。MXFP4では成り立たない数字である。しかも、H100を8基集めても、合計メモリは640GBだ。**1.56TBの重みは、そもそも載らない。**

誰かが怠けたわけではない。動かせる設備を持たない者は、それが動くかどうかを見極める手段も持たないのだ。

本章は「公開日と、到達日は、別の日付である」と書いた。公開後に見えてきたのは、その一段手前の事実だった。<br/>
**到達できない者は、到達できるかどうかさえ、誤って報告する。**

※ダウンロード数はHugging Face公式ページの表示値（Downloads last month）であり、重み公開の翌日に取得したものである。集計期間の解釈には注意を要する。


## 追記2（2026年8月17日）: 壁の高さは、規模に比例しない

本章は、「2.8兆パラメータ」という規模を前提に物理の壁を論じた。2026年8月14日、その前提を揺るがすデータが現れた。

### 同等性能が、4分の1の規模で出た

Z.aiが、GLM-5.3を発表した。公式の開発者ドキュメントは、このモデルをこう位置づけている。「そのプログラミングとエージェント能力は、Claude Fable 5と同等である」。

ベースモデルは、GLM-5.2と同じである。Z.aiは「すべての改善はポストトレーニングによる」と明記している。そのGLM-5.2は約744B。**Kimi K3の2.8兆パラメータの、およそ4分の1である。**

本章は、64という数字を「最低要件に近い現実」と書いた。その判断は、いまも変わらない。Moonshotの推奨構成は、重みの公開後も動いていない。

だが、本章は知らず知らずのうちに、もう1つの前提を置いていた。フロンティア級の性能には、フロンティア級の質量が要る、という前提だ。ここで一度、それに留保をつけなければならない。

### 物理の壁は、どこへ移ったのか

もっとも、GLM-5.3を動かすのに何が要るのかは、いまは検証できない。**重みが公開されていないからである。**

2026年8月17日時点で、Z.aiの公式開発者ドキュメントはAPIを "coming soon" と表示し、Hugging Faceへの導線も "Coming Soon" のままだ。量子化形式ごとのチェックポイント容量も、最小GPU構成も、公式には存在しない。

いまGLM-5.3について言えるのは、規模が小さいことと、性能が高いと自己申告されていること、この2つだけである。物理の壁が下がったのかどうかは、まだ誰にも測れない。

第2章から引き継いだ規律を、思い出しておきたい。自己申告のベンチマークは、独立測定ではない。GLM-5.3のスコアは、すべてZ.ai自身のハーネスで測られたものである。

### モダリティという、見落とされていた変数

もう1つ、見落とされがちな違いがある。公式ドキュメントは、GLM-5.3の入出力モダリティを**Text / Text**と記している。一方のKimi K3は、公式モデルカードで**Text, Image**。ネイティブ・マルチモーダルである。

同じ「フロンティア級」という言葉でくくられていても、扱える情報の種類が違う。規模を比べるだけでは、この差は見えてこない。

**4分の1の規模で並んだのは、テキストという1つの軸の上での話なのだ。**

※GLM-5.3のパラメータ数について、Z.ai公式はGLM-5.3固有の数値を公表していない。公式が述べているのは「GLM-5.2と同一のベースモデル」であることのみである。「743B」「744B」「約750B」「753B」という数字が流通しているが、いずれもGLM-5系列の別ソースに由来する。本追記が用いた「約744B」はGLM-5.2の公表値である。

## 追記3（2026年10月18日）: 壁の高さは、測れるようになった

（2026年10月18日追記）<br/>
GLM-5.3について言えるのは、「規模が小さいことと、性能が高いと自己申告されていること」の2つだけだ。追記2に、そう書いた。

その後、2つとも測れるようになった。

### 重みは、2週間で出た

2026年8月27日〜28日、Z.aiはGLM-5.3の重みをHugging Faceで公開した。

公式モデルカードが示す総パラメータ数は、**753B**。追記2で用いた「約744B」はGLM-5.2の公表値だったから、GLM-5.3固有の数値は、ここで初めて確定したことになる。配布ファイルは141分割のsafetensorsで、リポジトリ全体は**756GB**。テンソル型は、BF16・F8_E4M3・F32が混在する。

Kimi K3は、2.8兆パラメータをMXFP4で1.56TB。GLM-5.3は、753BをFP8混在で756GB。<br/>
**規模は4分の1、持たなければならない容量はおよそ半分である。**

ただし、公式モデルカードに最小GPU構成の記載はない。Kimi K3の「64」に当たる公式の推奨構成は、GLM-5.3には存在しない。

### 同じ物差しで、1点差になった

第2章の規律に従って留保していた「自己申告」も、ここで解ける。

Artificial AnalysisのIntelligence Index（v4.3.2）は、GLM-5.3（max）を**45**、Kimi K3（max）を**44**と表示している。4分の1の規模のモデルが、独立測定の上で、最大のオープンウェイトと**1点差で並んだ。**

ただし、追記2で触れたモダリティの差は残っている。Artificial Analysisの数値はテキストの指標であり、GLM-5.3の入力は、いまもテキストだけである。

### 三つ目の点：DeepSeek V4.1 Flash

2026年9月10日、DeepSeekが「DeepSeek-V4.1-Flash」をHugging Faceで公開した。

公式モデルカードによれば、バックボーン552Bのマルチモーダル混合専門家モデルである。トークンあたりの活性パラメータは、プリフィル時8B、デコード時16B。コンテキストは100万トークン、ライセンスはMIT。10月17日には、後継の「DeepSeek-V4.1-Flash-1017」が、同じMITライセンスで公開された。

同じ物差しで、V4.1 Flash（max）は**39**。GLM-5.3の45にも、Kimi K3の44にも届かない。だが、3つを並べると、1つの傾向が見えてくる。

| | 総パラメータ | 配布容量 | Intelligence Index（v4.3.2） | ライセンス |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56TB（MXFP4） | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756GB（FP8混在） | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | 未確認 | 39 | MIT |

フロンティア級の性能には、フロンティア級の質量が要る。追記2で留保をつけたこの前提は、独立測定によって、留保の正しさが裏づけられた。

**物理の壁は、規模に比例しない。だが、消えてもいない。**<br/>
753Bも552Bも、ローカルで動く数字ではない。

※DeepSeek-V4.1-Flashの総パラメータ数について、公式モデルカード本文は「552B backbone parameters」と記し、同カードのメタデータは「763B params」と表示している。本文はさらに「Engram conditional memory（196B parameters）」を別枠で挙げている。両者の差について公式の説明は見つからなかった。本追記は本文の552Bを採用し、Artificial Analysisも552Bを表示している。配布容量は本追記の執筆時点で公式の合計値を確認できなかったため、表では「未確認」とした。

※GLM-5.3の重み公開日について、Hugging Faceのコミット履歴は初回コミットを8月27日17:16（表示タイムゾーン不明）、コミット名を「Initial commit 0828」としている。報道（The New Stack、2026年8月28日）は公開日を8月28日としている。本追記は「8月27日〜28日」として扱う。Z.aiが「追加で2週間の包括的な安全性評価を実施した」と述べたとする記述は、同報道がZ.ai関係者のX投稿を引用したものであり、本書は一次資料を直接確認していない。

## 追記4（2026年10月19日）: デスクトップで動く、と当事者が書いた

（2026年10月19日追記）<br/>
「753Bも552Bも、ローカルで動く数字ではない」。追記3で、GLM-5.3とDeepSeek V4.1 Flashについてそう書いた。

ところが2026年10月15日、Metaは816Bのモデルについて、デスクトップで動くと書いた。

### 四つ目の点：Muse Spark Open

Muse Spark Openの重みは、Hugging Faceで65分割のsafetensorsとして配られている。テンソル型はBF16とF32。合計は**約1.64TB**（1,644,333,393,864バイト）である。本章の題「1.7テラバイト」に近い重さの扉が、もう1つ開いた。

総パラメータは、Kimi K3の約3割しかない。それなのに配布容量は、MXFP4で配られたKimi K3の1.56TBを上回る。<br/>
**規模とファイルの重さは、配布の精度しだいで逆転するのである。**

| | 総パラメータ | 配布容量 | Intelligence Index（v4.3.2） | ライセンス |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56TB（MXFP4） | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756GB（FP8混在） | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | 未確認 | 39 | MIT |
| **Muse Spark Open** | **816B** | **1.64TB（BF16）** | **39** | **Muse Model License** |

### 当事者が示した、実行の要件

公式モデルカードは、必要なメモリを「NVFP4で700GB以上、BF16で2TB」と示している。Kimi K3の「64」に当たる実行要件を、当事者がはっきり示したことになる。

Metaの公式ブログは、さらに踏み込む。Apple M5 UltraのMac Studio 2台とMLXがあれば、**デスクトップで動く**。この級のモデルでは初めてだ、というのである。1台あたり最大512GBの統合メモリを2台でつなぎ、合計1TBとして扱うのだと説明している。

だが、ここで計算が合わない。配布されているBF16の重みは、約1.64TB。2台の合計1TBには収まらない。収まるのは、モデルカードが示すNVFP4の700GB級である。ところが、このリポジトリで配られている重みは、BF16とF32だけだ。**どの精度で2台に載せるのか、ブログは書いていない。**

デスクトップで動くことを、本書は確認していない。当事者の記述として記録するにとどめる。追記3の「ローカルで動く数字ではない」に対して、当事者が反対のことを書いた。それがいまの状況である。

**壁は下がったと書かれた。だが、その壁を越える条件は、まだ書かれていない。**

※Muse Spark Openの総パラメータ数について、公式モデルカード本文とMetaの公式ブログは816Bとし、Hugging Faceのメタデータは822,036,529,664（822B）と表示している（BF16 821,906,490,368・F32 130,039,296）。両者の差について公式の説明は見つからなかった。本追記は本文の816Bを用いた。配布容量は、Hugging FaceのAPIが返す各safetensorsファイルのサイズの合計である（2026年10月19日取得）。

## 追記5（2026年12月5日）: 扉の重さは、上端で変わらなかった

（2026年12月5日追記）<br/>
追記4では、四つ目の点としてMuse Spark Openを加えた。その後、五つ目と六つ目の点が、重みを公開した。

### 五つ目の点：Kimi K3.1 Pro

2026年10月23日、Moonshot AIは、自社のサービスとAPIでKimi K3.1 Proを公開した。重みは予告どおり、11月4日にHugging Faceに出た。公開は無条件で、利用申請も要らない。

公式モデルカードによれば、Kimi K3を事後学習（post-train）したモデルである。総パラメータは2.8兆、アクティブは104B、コンテキストは約105万トークン。

Hugging FaceのAPIが返す値では、safetensorsは96分割、合計1,561,293,160,568バイト。**約1.56TB**である。追記1に記録したKimi K3の1.56TBと、同じだ。<br/>
**最上位の扉の重さは、変わらなかった。**

発表から重みの公開までは、12日。Kimi K3のときは10日だった。「公開日と到達日は、別の日付である」。追記1のこの言葉は、後継のモデルでも繰り返された。

### 六つ目の点：Amazon Ergo

2026年12月1日、AmazonがAmazon Ergoを公開した。

公式モデルカードによれば、開発したのはAmazon Frontier Model Research（FMR）。総パラメータは1.1兆、アクティブは55B、コンテキストは100万トークンである。配布形式は、MXFP4・MXFP8・BF16の3つ。MXFP4のリポジトリは、Hugging FaceのAPIの値で65分割、合計626,061,868,552バイト、**約626GB**である。

| | 総パラメータ | 配布容量 | 形式 | Intelligence Index（v5.0.2） |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8兆 | 約1.56TB | MXFP4 | 47 |
| Amazon Ergo | 1.1兆 | 約626GB | MXFP4 | 38 |
| Muse Spark Open | 816B | 約1.64TB | BF16 | 25 |
| GLM-5.3 | 753B | 756GB | BF16・F8 | 32 |

Amazon Ergoの配布容量は、Kimi K3.1 Proの約4割にとどまる。同じMXFP4どうしで比べて、容量は4割。Intelligence Indexは、47に対して38である。

### 物理の壁は、上端で動かなかった

壁の高さは、規模に比例しない。追記2でそう書き、追記3で独立測定がそれを裏づけた。今回、そこに2つの事実が加わった。

* 最上位のオープンウェイトは、1.56TBのまま、首位を保った
* その一段下に、半分以下の容量で38に届いたモデルが、米国から出た

**物理の壁は、上端では下がらなかった。下がったのは、その一段下である。**

なお、両モデルの公式な実行要件は確認できていない。確認できたのは、配布容量だけだ。容量が半分以下になったからといって、1台の機械に載るとは限らない。それは、別の問いとして残る。

※Kimi K3.1 Proの重みの公開日は、Moonshotの告知と報道（AICoder、2026年11月4日）による。Hugging Faceのリポジトリの初回コミットは2026年11月2日（UTC）で、公開前に作成されている。Amazon Ergoのリポジトリの作成日時も、Hugging FaceのAPIでは2026年11月23日（UTC）であり、公開日（12月1日）より前である。配布容量は、いずれも2026年12月5日にHugging FaceのAPIで取得したsafetensorsのサイズの合計である。

## 追記6（2026年12月27日）: 一段下の扉は、6分の1の重さになった

（2026年12月27日追記）<br/>
「物理の壁は、上端では下がらなかった。下がったのは、その一段下である」。追記5に、そう書いた。

12月、その一段下で、3つのモデルが重みを公開した。

* **DeepSeek V4.1 Flash 1214**（12月14日）：552B。配布容量は約510GB
* **Mistral 5 Flash**（12月17日・プレビュー版）：422B。配布容量は約258GB
* **GLM-5.4**（12月23日）：754B。配布容量は約780GB

首位のKimi K3.1 Proと並べてみよう。

| | 総パラメータ | 配布容量 | 動かすのに必要なメモリの目安（vLLM） | Intelligence Index（v5.1.1） |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8兆 | 約1.56TB | 1,874GB | 43 |
| Amazon Ergo | 1.1兆 | 約626GB | 980GB | 35 |
| GLM-5.4 | 754B | 約780GB | 936GB | 37 |
| DeepSeek V4.1 Flash 1214 | 552B | 約510GB | 614GB | 40 |
| Mistral 5 Flash | 422B | 約258GB | 310GB | 37 |

Mistral 5 Flashの配布容量は、Kimi K3.1 Proの約6分の1。それでいて、点数の差は6点である。

### 開発元が、8基で動くと書いた

追記5では、Kimi K3.1 ProとAmazon Ergoの公式な実行要件を確認できなかった。今回は、開発元の記述がある。Mistralの公式モデルカードは、必要なハードウェアをこう示している。

> 8xH100, 4xH200, 2xB200 or 2xB300

本章は、Moonshotが勧める「64アクセラレータ以上」から始まった。Mistral 5 Flashなら、H100で8基、B200で2基である。<br/>
64は推奨の構成、8は必要な構成だから、単純に割り算はできない。それでも、置き場所は変わった。

**データセンターの一区画が要る話から、サーバー1台の話になったのだ。**

### 同じ重さのまま、点数が上がった

GLM-5.4の総パラメータは、前の版のGLM-5.3とほとんど変わらない（753Bと754B）。ところが、同じ版の物差し（v5.0.2）で測ると、GLM-5.3の32に対して、GLM-5.4は42だった。Z.aiは、一部の層を2回通す構造（Loop Transformer）によるものだと説明している。

Z.aiはさらに、GLM-5.4の知能を「2兆〜3兆パラメータ級に匹敵する」と書いた。これは[当事者]の記述である。独立測定では、2.8兆のKimi K3.1 Proが43、GLM-5.4が37だった。

**近づいたことは測られた。並んだことは、測られていない。**

### 壁は、二つの高さに分かれた

* 首位（43）に届くには、いまも1.56TBを持たなければならない
* 首位から3〜6点下でよければ、258〜780GBで足りる

「開放は、能力の配布を意味しない」。本章のこの一文は、首位については、いまも変わらない。<br/>
**だが、その一段下では、サーバー1台を持つ企業に、扉が開き始めた。**

開いた扉を商用で通れるかどうかは、条文が決める。次章の追記6に記す。

※配布容量は、Hugging FaceのAPIが返すsafetensorsのサイズの合計である（2026年12月28日取得。GLM-5.4は780,238,652,828バイト、DeepSeek V4.1 Flash 1214は510,296,712,944バイト、Mistral 5 Flashは258,266,030,870バイト）。必要なメモリの目安は、推論ソフトウェアvLLMの公式レシピにある最小値で、おおむね重みの容量に1.2を掛けた計算値である。開発元の公表値ではなく、本書は実機で確かめていない。DeepSeek V4.1 Flashの552Bは本体の値で、Hugging Faceのメタデータは付属の部分を含めて763Bと表示している。

### 参考文献

1. Moonshot AI「Kimi K3 Tech Blog: Open Frontier Intelligence」（64アクセラレータ以上のスーパーノード推奨／MXFP4ウェイト・MXFP8アクティベーション／Stable LatentMoE 896エキスパート中16アクティブ／API $3・$15、キャッシュヒット時入力$0.30）
   <https://www.kimi.com/blog/kimi-k3>
2. Artificial Analysis「gpt-oss-120b – Intelligence, Performance & Price Analysis」（cost-per-task比較：Fable 5 $2.75／GPT-5.6 Sol $1.04／Kimi K3 $0.94／GLM-5.2 $0.47／DeepSeek V4 Pro $0.04／Llama 4 Maverick $0.03）
   <https://artificialanalysis.ai/models/gpt-oss-120b>
3. Nathan Lambert & Florian Brand（Interconnects）「Open models recap: more on Kimi K3, Qwen 3.8, Xi's WAIC speech, distillation, the open-closed gap, and what's next」（2026年7月22日・重みのロードだけでB300ノード1台／ファインチューニング可能化に相当な工数／Kimi APIは需要過多で機能不全）
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>
4. Satoshi Yamauchi「The Edge of Intelligence — AIがあなたのデバイスで動く時代」（Leading.AI・CC BY 4.0）
   <https://github.com/Leading-AI-IO/edge-ai-intelligence>
5. MarkTechPost「Moonshot AI Releases Kimi K3: A 2.8 Trillion Parameter Open MoE Model With Kimi Delta Attention and 1M Context」（2026年7月16日）
   <https://www.marktechpost.com/2026/07/16/moonshot-ai-releases-kimi-k3-a-2-8-trillion-parameter-open-moe-model-with-kimi-delta-attention-and-1m-context/>
6. Moonshot AI「moonshotai/Kimi-K3」Hugging Face 公式モデルカード（総パラメータ2.8T／アクティブ104B／896エキスパート中16／コンテキスト1,048,576トークン／MXFP4ウェイト・MXFP8アクティベーション／推奨エンジン vLLM・SGLang・TokenSpeed／ダウンロード数2,850）
   <https://huggingface.co/moonshotai/Kimi-K3>
7. 竹元かつみ「Fable 5に迫る『Kimi K3』オープンウェイト版が公開。MXFP4形式で1.56TB」PC Watch（2026年7月28日・MXFP4形式1.56TB／64基以上のアクセラレータによるスーパーノード推奨／Kimi K3 License）
   <https://pc.watch.impress.co.jp/docs/news/2128308.html>
8. Z.AI DEVELOPER DOCUMENT「GLM-5.3 - Overview」（GLM-5.2と同一ベースモデル／コンテキスト長1M／最大出力128K／入出力モダリティText・Text／API "coming soon"／CyberGym 84.5%／ExploitBench 24.4%→54.4%）
   <https://docs.z.ai/guides/llm/glm-5.3>
9. Moonshot AI「MoonshotAI/Kimi-K3」GitHub 公式リポジトリ（総パラメータ2.8T／アクティブ104B／896エキスパート中16／レイヤー93／モダリティ Text, Image／MXFP4ウェイト・MXFP8アクティベーション）
   <https://github.com/MoonshotAI/Kimi-K3>
10. Nathan Lambert（Interconnects）「GLM-5.3: How Chinese labs keep stride with the frontier」（2026年8月14日・約750Bでエージェンティック・コーディングのフロンティアに位置／RL環境は蒸留できないという指摘）
   <https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride>

（2026年10月18日追記）<br/>
11. Z.ai「zai-org/GLM-5.3」Hugging Face 公式モデルカード（753B params／141分割safetensors・リポジトリ合計756GB／テンソル型BF16・F8_E4M3・F32／License: glm-5.3／初回コミット2026年8月27日「Initial commit 0828」）
   <https://huggingface.co/zai-org/GLM-5.3>
12. DeepSeek「deepseek-ai/DeepSeek-V4.1-Flash」Hugging Face 公式モデルカード（552B backbone／活性8B（prefill）・16B（decode）／Engram conditional memory 196B／コンテキスト1M／MIT License／初回コミット2026年9月10日）
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
13. DeepSeek「deepseek-ai/DeepSeek-V4.1-Flash-1017」Hugging Face 公式モデルカード（MIT License／初回コミット2026年10月17日／ベンチマークは自社測定）
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>
14. Artificial Analysis「GLM-5.3」「Kimi K3」「DeepSeek V4.1 Flash」（Intelligence Index v4.3.2：GLM-5.3（max）45／Kimi K3（max）44／DeepSeek V4.1 Flash（max）39、2026年10月18日閲覧）
   <https://artificialanalysis.ai/models/glm-5-3>
   <https://artificialanalysis.ai/models/kimi-k3>
   <https://artificialanalysis.ai/models/deepseek-v4-1-flash>
15. The New Stack「Z.ai's GLM-5.3 goes open weight, but its new license aims at hyperscalers」（2026年8月28日・Z.ai関係者のX投稿「追加で2週間の包括的な安全性評価」を引用）
   <https://thenewstack.io/zai-glm-weights-license/>

（2026年10月19日追記）<br/>
16. Meta「meta-models/Muse-Spark-Open-816B-A42B」Hugging Face 公式モデルカード（816B total／42B active／必要メモリ NVFP4で700GB以上・BF16で2TB／Hugging Faceメタデータ822B params／65分割safetensors・合計1,644,333,393,864バイト／テンソル型BF16・F32／License: Muse Model License）
   <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>
17. Meta「Muse Spark Open」（2026年10月15日・Apple M5 Ultra Mac Studio 2台とMLXでデスクトップ実行／1台あたり最大512GB・合計1TBの統合メモリ／精度の記載なし）
   <https://research.meta.ai/blog/muse-spark-open>
18. Artificial Analysis「Muse Spark Open」（Intelligence Index v4.3.2：Muse Spark Open（Xhigh）39／816B total・42B active／Open weights、2026年10月19日閲覧）
   <https://artificialanalysis.ai/models/muse-spark-open>

（2026年12月5日追記）<br/>
19. Moonshot AI「moonshotai/Kimi-K3.1-Pro」Hugging Face 公式モデルカード（Kimi K3からの事後学習／2.8T total・104B activated／1,048,576トークン／96分割safetensors・合計1,561,293,160,568バイト／gated: false／License: kimi-k3.1-pro／初回コミット2026年11月2日（UTC）、2026年12月5日取得）
    <https://huggingface.co/moonshotai/Kimi-K3.1-Pro>
20. Amazon「Amazon-FMR/Ergo」Hugging Face 公式モデルカード（開発Amazon Frontier Model Research／Release date: December 1, 2026／1.1T total・55B active／256ルーテッドエキスパート中8＋共有1／100万トークン／MXFP4・65分割safetensors・合計626,061,868,552バイト／License: Amazon Ergo Open-Weights License、2026年12月5日取得）
    <https://huggingface.co/Amazon-FMR/Ergo>
21. Amazon「Introducing Amazon Ergo: A fast, cost-effective open-weights model」（2026年12月1日）
    <https://www.aboutamazon.com/amazon-ergo>
22. Artificial Analysis「Kimi K3.1 Pro」「Amazon Ergo」（Intelligence Index v5.0.2：Kimi K3.1 Pro 47／Amazon Ergo 38、いずれもOpen weights model、2026年12月5日閲覧）
    <https://artificialanalysis.ai/models/kimi-k3-1-pro>
    <https://artificialanalysis.ai/models/amazon-ergo>
23. AICoder「Moonshot Releases Kimi K3.1 Pro Open Weights on Hugging Face」（2026年11月4日・公式アカウントが11月4日16:00 UTCに重みの公開を告知）
    <https://www.aicoder.com/news/news-20261104-kimi-k3-1-pro-open-weights-released-hugging-face-2-8t-mxfp4-license-20m-maas-clause>

（2026年12月27日追記）<br/>
24. Z.ai「zai-org/GLM-5.4」Hugging Face 公式リポジトリ（重みの公開2026年12月23日／753,985,860,610パラメータ／282分割safetensors・合計780,238,652,828バイト／MXFP8、BF16版は約1.51TB、2026年12月28日取得）
    <https://huggingface.co/zai-org/GLM-5.4>
25. Z.ai「GLM-5.4: Toward Generalized Coding with Our First Loop Transformer」（2026年11月23日・"reaching intelligence levels comparable to 2T-3T parameter models"）※[当事者]
    <https://z.ai/blog/glm-5.4>
26. Mistral AI「mistralai/NemoChonk-Flash-422B-A24B-Preview」Hugging Face 公式モデルカード（Mistral 5 Flash Preview／422.1B total・24.1B active／Required hardware：8xH100, 4xH200, 2xB200 or 2xB300／13分割safetensors・合計258,266,030,870バイト、2026年12月28日取得）
    <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview>
27. DeepSeek「deepseek-ai/DeepSeek-V4.1-Flash-1214」Hugging Face 公式リポジトリ（公開2026年12月14日／48分割safetensors・合計510,296,712,944バイト／MIT License、2026年12月28日取得）
    <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>
28. vLLM Project 公式レシピ（vram_minimum_gb：Kimi K3.1 Pro 1,874／Amazon Ergo 980／GLM-5.4 936／DeepSeek V4.1 Flash 1214 614／Mistral 5 Flash 310、2026年12月28日取得）
    <https://github.com/vllm-project/vllm/tree/main/recipes/models>
29. Artificial Analysis「Comparison of Open Source Models」（Intelligence Index v5.1.1、2026年12月28日閲覧）
    <https://artificialanalysis.ai/models/open-source>

※重みサイズ（BF16 約5.6TB／INT8 約2.8TB／INT4 約1.4TB）は、Moonshotが公表した総パラメータ数2.8兆からの算術推計であり、公式が開示した数値ではない。2026年7月27日の実配布形式はMXFP4で、報じられたファイルサイズは1.56TBである（PC Watch、2026年7月28日）。

<br/>

---

# 第4章: ライセンスなき公開

2026年7月18日の時点で、Kimi K3について確認できないことが1つあった。

**どの条件で使っていいのか、である。**

## 独立評価機関の台帳では、Proprietaryだった

独立評価機関Vals AIのKimi K3のページには、こう記されていた。「License type: Proprietary（contact us to get access）」。Artificial Analysisの表示は、「weights not publicly available」だった。

世界最大のオープンウェイトモデルが、発表から2日経っても、独立機関のデータベースの上ではプロプライエタリだったのである。皮肉ではない。配布の状態を外から見ている第三者が、正確に記録しただけのことだ。

ここで、独立性の序列をはっきりさせておこう。Moonshotの発表は、「オープンにする」という**意思**の表明である。Vals AIとArtificial Analysisの表示は、「まだ配布されていない」という**状態**の観測である。

**意思より、状態のほうが強い。**

## 前例はあるが、条文はない

本書の調査では、K3の正式なライセンス全文を見つけられなかった。再配布の条件も、軍事利用の制限があるのかも、修正版を公開する義務があるのかも、分からないままである。

見つかったのは、前の世代の条文だけだった。Kimi K2系のライセンスは、Modified MIT。**月間アクティブユーザー1億人超、または月間収益2,000万ドル超**の商用サービスには、UIに「Kimi K2 / K2.5」と明示する義務が生じる。

一部の専門メディアは、K3も同じModified MITだと報じている。だが、それは前例からの推定であって、条文を確認したわけではない。K2がModified MITだったからといって、K3もそうだとは限らないのだ。

なぜ、これが重要なのか。オープンウェイトが産業を壊す力の大きさは、ライセンスが直接決めるからである。商用利用は自由か。再配布は自由か。軍事利用に制限はあるか。修正版を公開する義務はあるか。

**この4つの組み合わせしだいで、同じ重みが、まったく違う戦略資産になる。**

## 「オープンウェイト」は「オープンソース」ではない

ここで、言葉の意味を押さえておきたい。

**オープンソース**とは、ソフトウェアの設計図が公開され、誰でも再現・改変・再配布できる状態を指す。**オープンウェイト**とは、学習済みパラメータのファイル**だけ**が公開された状態を指す。

Kimi K3で公開が予定されているのは、後者である。学習パイプラインは公開されない。アーキテクチャの完全なソースコードも公開されない。学習データそのものも、公開されない。

これを「オープンソース」と呼んでよいという学術的・技術的な合意は、できていない。しかも、Modified MITのような閾値条項（MAU 1億人／月商2,000万ドル）は、無条件の再配布と商用利用を認めるOSI（Open Source Initiative）の定義から外れている。

Metaも、同じ構造を持つ。Llama 4 Community Licenseには、MAU 7億人という上限がある。真に寛容なのは、Apache 2.0で公開されたOpenAIのgpt-oss-120bだ。だが、そのIntelligence Indexは24にとどまる。

**寛容さと能力は、いま逆相関している。**<br/>
最もオープンなライセンスを持つモデルは、フロンティアから最も遠い。フロンティアに最も近いオープンウェイトは、ライセンスすら明かしていない。

```mermaid
graph LR
    A["『オープン』の4層<br/>──────<br/>どこまで開かれているか"] --> B["① 重み<br/>──────<br/>K3: 公開予定（7/27）<br/>現時点では未配布"]
    A --> C["② 学習データ<br/>──────<br/>非公開"]
    A --> D["③ 学習コード<br/>──────<br/>非公開"]
    A --> E["④ ライセンス条文<br/>──────<br/>未確認<br/>K2系はModified MIT"]
    B --> F{"再現できないものを<br/>検証したと呼べるか<br/>──────<br/>制度の壁"}
    C --> F
    D --> F
    E --> F
    F --> G["寛容さと能力の逆相関<br/>──────<br/>gpt-oss-120b: Apache 2.0／Index 24<br/>Llama 4: MAU 7億上限／Index 14<br/>Kimi K3: 条文未確認／Index 57"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style D fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

※上図の「公開予定（7/27）」「ライセンス条文＝未確認」は2026年7月18日時点の状態である。両者は7月27日に確定した。本章末の追記を参照。

## 6日間で、事実基盤が一斉に更新される

本書を書いているのは、2026年7月18日。この先のわずか6日のあいだに、3つのことが続けて起きる。

* **7月27日**：Moonshotが予告した全重みの公開日。ここで初めて、第三者による独立検証が可能になる
* **8月1日**：米国大統領令（EO 14409）の60日期限。NSA等による「対象フロンティアモデル」の基準が具体化する
* **8月2日**：EU AI ActのGPAI義務について、**執行権限が発効する**

つまり本書は、**構造が確定する直前に、構造を書いている。**

これは弱点ではない。この6日間で何が確定し、何が確定しないのか。それを、いま言葉にしておくことにこそ意味がある。確定した後で書けば、解説になる。確定する前に書けば、検証できる予測になる。

本書の予測は、こうだ。

**7月27日に重みが公開されても、特権的なオープンは解消しない。**

64アクセラレータの要件は残る。1.4〜5.6TBの質量も残る。ライセンスに閾値条項が入っていれば、大規模な商用利用ほど条件が付く。解消するのは、検証できないという問題だけである。手が届かないという問題は、消えない。

## 誰も鍵をかけていない。だが、誰も入れない

第3章の物理の壁と、本章の制度の壁。2つの壁は、同じ1つのことを、別の角度から語っている。

**開放は、宣言でも意思でもなく、状態である。**

状態としての開放には、重みを配るだけでは足りない。実行できる資源と、使ってよい条件と、再現できる材料が要る。いまのKimi K3には、その4つのうち1つもそろっていない。あるのは、予定だけだ。

次章では、視点を変える。仮に、すべてがそろったとしよう。重みが配られ、条件が示され、誰かが動かせるようになった。<br/>
そのとき、**AIラボは何を売って生きていくのか。**

## 追記（2026年7月28日）: 条文は、存在した

本章の題は「ライセンスなき公開」である。2026年7月18日の時点で、K3の正式なライセンス全文は見つからなかった。

7月27日、条文は公開された。**本章の題は、もう成り立たない。**

### 当たったこと1: 閾値条項は、入っていた

「ライセンスに閾値条項が入っていれば、大規模な商用利用ほど条件が付く」。本章はそう予測した。公開された条文には、2つの閾値があった。

* **Model as a Service**として提供する事業で、関連会社を含む総収入が連続12ヶ月で**2,000万ドル**を超える場合、商用利用の前にMoonshot AIとの個別契約が必要
* 月間アクティブユーザー**1億人**超、または月間売上**2,000万ドル**超の商用製品・サービスでは、UIに「Kimi K3」を目立つ形で表示する義務

K2系の閾値（MAU 1億人／月商2,000万ドル）と、同じ水準である。**条文は新しくなったが、閾値は動かなかった。**

### 当たったこと2: Modified MITではなかった

「一部の専門メディアは、K3も同じModified MITだと報じている。だが、それは前例からの推定であって、条文を確認したわけではない」。本章は、そうも書いた。

公開された条文の名は、「**Kimi K3 License**」。Hugging Faceの公式モデルカードには、コードリポジトリも重みも、このライセンスの下にあると記されている。Modified MITではない。建て付けはMITに近いが、名前も条件も別のものだった。

前例からの推定は、外れた。「前例はあるが、条文はない」と書いて推定を拒んだ本章の判断は、結果として正しかったことになる。

### それでも、残ったもの

開放は、宣言でも意思でもなく、状態である。そして状態としての開放には、重みの配布、実行できる資源、使ってよい条件、再現できる材料の4つが要る。本章は、そう整理した。

7月27日にそろったのは、そのうち**2つ**である。重みは配られた。条件は示された。だが、動かすのに64アクセラレータが要ることは変わらない。学習データと学習コードは、いまも公開されていない。

誰も鍵をかけていない。条件も貼り出された。<br/>
それでも、入れる者は限られている。


## 追記2（2026年8月17日）: 条文を出さずに、時間で縛る

7月27日にKimi K3の条文が公開され、「ライセンスなき公開」という本章の題は成り立たなくなった。

ところがその3週間後、**この題が別の意味でよみがえる事例が現れた。**

### 公開されたのは、モデルではなく予定である

2026年8月14日、Z.aiがGLM-5.3を発表した。その日から、GLM Coding Planの全ユーザーが利用できる。

だが、重みは公開されていない。ライセンス条文も存在しない。

公開の条件としてZ.aiが挙げるのは、条文でも日付でもない。「**安全性評価とハードニングの完了**」である。

前の世代のGLM-5.2は、閾値条項のないMITライセンスで公開された。だが、GLM-5.3にも同じライセンスを採るとは、Z.aiは一度も述べていない。本章が7月に書いた一文が、そのまま当てはまる。<br/>
**前例はあるが、条文はない。**

### 理由が、変わった

Kimi K3の重みが公開されなかったのは、10日間だった。理由は語られていない。

GLM-5.3は違う。Z.aiは、理由をはっきりと述べている。公式ドキュメントによれば、GLM-5.3はCyberGymで84.5%を記録し、ExploitBenchのスコアは24.4%から54.4%へと倍増した。そこで同社は、**デュアルユースのリスク**を理由に、段階的なリリースを選んだ。まず、選ばれたセキュリティパートナーが、管理された環境で評価する。APIと重みは、その後に続くという順序である。

これは、条文による制限とは別のものだ。Kimi K3は、公開したうえで条文で縛った。GLM-5.3は、条文を出す前に、公開そのものを時間で区切っている。

閾値条項が縛るのは、大規模な商用利用者だけである。公開時期の段階化は、**すべての利用者を等しく待たせる。**

### 特権的なオープンの、第二形態

重みの配布、実行できる資源、使ってよい条件、再現できる材料。状態としての開放に要るこの4つのうち、2026年8月17日の時点で、GLM-5.3にそろっているものは**ゼロである。**

重みは未公開。実行要件は不明。条件は未公表。学習データも学習コードも出ていない。使えるのは、有償プランを通じたアクセスだけだ。

Kimi K3は、「公開されているが、到達できない」状態だった。GLM-5.3は、「公開されると告げられているが、まだ公開されていない」状態である。**同じ言葉が、2つの異なる状態を指しているのだ。**

そして、Z.aiが語った理由は、第7章の論点へとつながる。安全性を理由に公開を遅らせるという判断は、審査の一形態である。違うのは、審査をしているのが規制当局ではなく、**モデルを作った当事者自身**だという点だ。

※GLM-5.3のライセンス名・条文は、2026年8月17日時点で公表されていない。Z.ai公式の開発者ドキュメントにもライセンスに関する記述は存在しない。一部の第三者サイトがMITライセンスを前提とした記述を掲載しているが、いずれもGLM-5系列の前例からの推定であり、GLM-5.3の条文確認ではない。

※ウェイト公開時期について「ローンチから約2週間後」とする記述が複数の媒体で流通しており、Z.ai公式ブログ本文に該当文言があるとされる。本追記の執筆時点で公式ブログ本文の直接取得はできておらず、この一点は報道ベースの情報として扱う。

## 追記3（2026年10月18日）: 条文は出た。MITではなかった

（2026年10月18日追記）<br/>
GLM-5.3にも同じライセンスを採るとは、Z.aiは一度も述べていない。追記2に、そう書いた。

2026年8月27日〜28日、重みとともに条文が出た。名前は「GLM-5.3 License」。**MITではなかった。**<br/>
報道ベースとして留保していた「ローンチから約2週間後」という公開時期も、そのとおりになった。

### 閾値は、500倍になった

GLM-5.3 Licenseは、使用・複製・改変・配布・再ライセンス・販売を認めている。そこに加えられた条件は、1つだけだ。

「Model as a Service」。第三者に推論または微調整へのアクセスを提供し、入力・パラメータ・学習データを実質的に制御させる形態を、条文はそう呼ぶ。これを運営する者は、**本人と関連会社の合算収入が連続する12ヶ月で100億ドルを超える場合、商用利用の前にZ.AIの安全審査を通過しなければならない。** 審査の範囲と方法は、Z.AIが定める。

Kimi K3 Licenseが個別契約を求めたのは、Model as a Service事業の年間総収入2,000万ドルからだった。GLM-5.3 Licenseの閾値は、その500倍にあたる。MAU条項はなく、帰属表示の義務も、通常の著作権表示にとどまる。

縛られる相手は、少なくなった。だが、縛り方が変わった。Kimi K3の条文が求めたのは、契約である。GLM-5.3の条文が求めるのは、**モデルを作った当事者による審査**なのだ。

安全性を理由に公開を遅らせる判断を、追記2は「当事者自身による審査」と呼んだ。その審査は、公開の後も、条文の中に生き残った。<br/>
**時間の壁は解け、審査は条文へ移ったのである。**

### 四つのうち、揃ったもの

状態としての開放に要る4つは、8月17日の時点ではゼロだった。それが10月18日には、こうなっている。

* 重みの配布：**揃った**（Hugging Face、753B、756GB）
* 実行できる資源：**測れるようになった**。公式の最小構成は示されていない
* 使ってよい条件：**揃った**（GLM-5.3 License）
* 再現できる材料：学習データの公開は確認できなかった

「公開されているが、到達は限られる」。GLM-5.3は、Kimi K3と同じ状態に落ち着いた。第二形態は、2週間で第一形態に戻ったのだ。

### 条文のない公開も、ある

同じころ、DeepSeekは、V4.1 Flash（9月10日）とV4.1-Flash-1017（10月17日）をMITライセンスで公開している。閾値条項はない。審査条項もない。

本章の題は「ライセンスなき公開」である。その逆の、**制限なきライセンスの公開**が、同じ中国から、同じ2ヶ月のあいだに出てきたのだ。

3つを並べてみよう。

| | 発表から条文確定まで | 条文 | 閾値 |
|---|---|---|---|
| Kimi K3 | 10日（7月27日に重みと同時） | Kimi K3 License | MaaS年商2,000万ドル／MAU1億 |
| GLM-5.3 | 約2週間（8月27日〜28日に重みと同時） | GLM-5.3 License | MaaS合算収入100億ドル（安全審査） |
| DeepSeek V4.1 Flash | 0日（9月10日に重みと同時） | MIT | なし |

**「中国製オープンウェイト」と、ひとくくりには語れない。**<br/>
特権的なオープンは、国の属性ではない。条文と容量が決める、1つひとつの状態である。

本章が7月に書いた一文は、3つの事例を経ても変わらない。開放は、宣言でも意思でもなく、状態である。

※GLM-5.3 Licenseの条文は、Hugging Faceリポジトリ内のLICENSEファイル（4.26kB）で確認した。本追記の要約は、収入閾値（100億ドル・連続12ヶ月）、安全審査の主体（Z.AI）、Model as a Serviceの定義（埋め込み型のエンドユーザー機能と単純なリクエスト中継は除外）に限る。再配布時の条件、派生モデルへの条文継承の要否は、本追記では検証していない。

## 追記4（2026年10月19日）: 米国の条文が、Kimi K3と同じ線を引いた

（2026年10月19日追記）<br/>
閾値つきのオープンの例として、本章はMetaの「Llama 4 Community License」を挙げた。MAU 7億人という上限を持つ条文である。

2026年10月15日、Metaは、新しい条文「Muse Model License」とともにMuse Spark Openを公開した。<br/>
**MAU条項は、なくなった。代わりに入ったのは、収益の線である。**

### 線は、Kimi K3と同じ位置にある

条文の第3条は、「Model as a Service」を、本人または関連会社が第三者にAPI等でAIモデルへのアクセスを提供し、その出力を受け取らせる事業と定めている。この事業を行い、**本人と関連会社の総収入が、連続する12ヶ月のいずれかで2,000万ドルを超える場合**には、Metaに通知し、別途の書面契約を結ばなければならない。それまでは、その事業でMuse Spark Openを提供できない。<br/>
社内利用、研究、Model as a Serviceでない商用活動、自社製品の機能としての組み込みは、対象外である。

思い出してほしいのが、追記1に記録したKimi K3 Licenseだ。Model as a Serviceとして提供する事業で、関連会社を含む総収入が連続12ヶ月で2,000万ドルを超えれば、Moonshot AIとの個別契約が要る。

**額も、期間も、対象の事業形態も同じである。** GLM-5.3 Licenseの閾値（100億ドル）と比べれば、500分の1にあたる。

本章は、閾値条項を中国製オープンウェイトの条文で追ってきた。いま、米国で最も高性能なオープンウェイトの条文が、その1つと同じ線を引いた。「特権的なオープンは、国の属性ではない」。追記3のこの一文は、米国の条文でも成り立ったのだ。

### 表示と派生物は、より広い

閾値の位置は同じでも、条件の及ぶ範囲は広い。

* **表示義務**：Muse Spark Openまたはその派生物を使う製品・サービスは、UI・ドキュメント・ウェブサイト・設定画面のいずれかに「Built with Muse Spark Open」を目立つ形で表示しなければならない。規模の閾値はない。Kimi K3 Licenseの表示義務は、MAU1億人超または月間売上2,000万ドル超の製品に限られていた
* **派生物**：条文は「派生物」を、本ソフトウェア**またはその出力**を使って作成・学習・改変（微調整を含む）・**蒸留**・改良したAIモデルと定義する。Metaは出力の所有権を主張しないが、出力で作ったモデルは派生物として条文の内側に入る
* **利用規約**：Usage Policy（別紙A）が条文に組み込まれており、その遵守が条件である

第6章で論じる蒸留が、ここでは告発ではなく、条文の定義語として姿を現している。

### 逆相関は、上端でしか成り立たなくなった

本章の図は、「寛容さと能力の逆相関」を描いた。使った値は、いずれも2026年7月時点・v4.1のものである。現行の物差し（v4.3.2）で並べ直すと、こうなる。

| | ライセンス | 閾値・条件 | Intelligence Index（v4.3.2） |
|---|---|---|---|
| gpt-oss-120b | Apache 2.0 | なし | 12 |
| DeepSeek V4.1 Flash | MIT | なし | 39 |
| Muse Spark Open | Muse Model License | MaaS総収入2,000万ドル（12ヶ月）／表示義務／利用規約 | 39 |
| Kimi K3 | Kimi K3 License | MaaS総収入2,000万ドル（12ヶ月）／MAU1億・月商2,000万ドルで表示 | 44 |
| GLM-5.3 | GLM-5.3 License | MaaS合算収入100億ドル（安全審査） | 45 |

上端の44と45は、どちらも閾値つきの条文である。だが39の位置では、MITと閾値つきの条文が同点で並んだ。

**寛容さと能力の逆相関は、上端でしか成り立たなくなった。**

### 四つのうち、揃ったもの

* 重みの配布：**揃った**（Hugging Face、BF16で約1.64TB）
* 実行できる資源：**当事者が書いた**（デスクトップ2台。精度は書かれていない。第3章の追記4）
* 使ってよい条件：**揃った**（Muse Model License）
* 再現できる材料：本追記では確認していない

※二次的な解説（Interconnects、2026年10月17日）は、この閾値を「事業全体で月2,000万ドル超」と紹介した。条文の文言は「連続する12ヶ月のいずれかで2,000万ドル超」であり、対象はModel as a Serviceの事業に限られる。期間の読み方で12倍の差が出る。本追記は条文の文言を用いた。

## 追記5（2026年12月5日）: 同じ線に三つ目の条文が並び、時間の壁が戻ってきた

（2026年12月5日追記）<br/>
Muse Model Licenseは、Kimi K3 Licenseと同じ額・同じ期間の線を引いた。追記4で見たその線に、三つ目の条文が並んだ。

そして、追記3で一度は消えた時間の壁が、2つのラボで戻ってきた。

### Kimi K3.1-Pro License：一字一句、同じ条文

Kimi K3.1 Proの条文の名は、「Kimi K3.1-Pro License」である。Hugging Faceにある2つのLICENSEファイルを突き合わせてみると、モデル名を除いて、**本文はKimi K3 Licenseと一字一句同じ**だった。

Model as a Serviceの総収入2,000万ドル（連続12ヶ月）という線も、月間アクティブユーザー1億人または月間売上2,000万ドルでの表示義務も、そのまま残っている。どちらの条文の第4条も、社内利用と、**Moonshotの公式製品または認定推論パートナーを通じた利用**を、2つの条件から外している。

### Amazon Ergo Open-Weights License：三つ目の、同じ線

Amazon Ergoの条文の第3条は、こう定める。本人または関連会社がModel as a Serviceの事業を行い、**本人と関連会社の総収入が、連続する12ヶ月のいずれかで2,000万ドルを超える場合**、その事業でErgoを提供する前に、Amazonと別途の書面契約を結ばなければならない。社内利用、研究、Model as a Serviceでない商用活動、自社製品の機能としての組み込みは、対象外である。

額も、期間も、対象の事業形態も、Kimi K3・Muse Spark Openと同じだ。**中国の1社と米国の2社が、同じ線を引いたのである。**

違いもある。

* **表示義務**：本追記が読んだ範囲の条文に、モデル名の表示義務はない
* **禁止条項**：第4条は、Ergoを使って学習データを逆算・再構成する試みを禁じる
* **利用規約**：Acceptable Use Policy（別紙A・2026年12月1日付）の遵守が条件である

### 時間の壁が、戻ってきた

GLM-5.3は約2週間で重みを公開し、第二形態は第一形態に戻った。追記3に、そう記録した。ところがその後、2つのラボが、重みを出さないまま旗艦モデルを世に送り出した。

* **GLM-5.4**（Z.ai・2026年11月23日）：公式ブログは「必要な安全性の強化（safety hardening）を終えた後、責任ある形で重みを公開する予定」と書く。日付も条文も示されていない。Artificial Analysisは**Proprietary model**として42と表示している
* **MiniMax M4**（MiniMax・2026年12月3日）：MiniMaxはオープンウェイトの旗艦と呼んでいるが、報道によれば、重みは社内と第三者の安全性評価の後に公開するとされ、GitHubのリポジトリに重みと条文はない。Artificial Analysisは**Proprietary model**として47と表示している

MiniMax M4の47は、オープンウェイトの首位、Kimi K3.1 Proの47と並ぶ。だが、いまダウンロードできるのは片方だけだ。<br/>
**同じ点数でありながら、一方は「オープン」、もう一方は「プロプライエタリ」と記録されている。**

「公開されたのは、モデルではなく予定である」。追記2でGLM-5.3について書いたことが、GLM-5.4とMiniMax M4にも当てはまる。しかも今回は、その予定に日付がない。

### 逆相関は、上端でしか成り立たない

追記4の表を、現行の物差し（v5.0.2）で並べ直そう。

| | ライセンス | 閾値・条件 | Intelligence Index（v5.0.2） |
|---|---|---|---|
| gpt-oss-120b | Apache 2.0 | なし | 4 |
| Muse Spark Open | Muse Model License | MaaS総収入2,000万ドル（12ヶ月）／表示義務／利用規約 | 25 |
| DeepSeek V4.1 Flash 1017 | MIT | なし | 32 |
| GLM-5.3 | GLM-5.3 License | MaaS合算収入100億ドル（安全審査） | 32 |
| Amazon Ergo | Amazon Ergo Open-Weights License | MaaS総収入2,000万ドル（12ヶ月）／利用規約 | 38 |
| Kimi K3.1 Pro | Kimi K3.1-Pro License | MaaS総収入2,000万ドル（12ヶ月）／MAU1億・月商2,000万ドルで表示 | 47 |

上端の47と38は、どちらも2,000万ドルの線を引く条文である。32の位置では、ここでもMITと閾値つきの条文が同点で並んだ。

**物差しが変わっても、追記4の結論は動かなかった。**

### 四つのうち、揃ったもの

Kimi K3.1 ProとAmazon Ergoについて、4つの条件を確かめておく。

* 重みの配布：**揃った**（Kimi K3.1 Pro 約1.56TB／Amazon Ergo 約626GB。第3章の追記5）
* 実行できる資源：本追記では、公式な要件を確認していない
* 使ってよい条件：**揃った**（いずれも条文を確認した）
* 再現できる材料：本追記では確認していない

GLM-5.4とMiniMax M4は、4つのうち、まだ1つもそろっていない。

※Kimi K3 LicenseとKimi K3.1-Pro Licenseの比較は、Hugging Faceの各リポジトリのLICENSEファイル（2026年12月5日取得）の本文を、空白を正規化し、モデル名を同じ文字列に置き換えたうえで照合した結果である。Amazon Ergo Open-Weights Licenseは、Hugging FaceのAmazon-FMR/Ergo内のLICENSE.md（6,391文字）で確認した。条文の「Amazon」は、EEA・スイス・英国の利用者についてはAmazon Media EU S.à r.l.、それ以外はAmazon.com Services LLCと定義されている。MiniMax M4の重みに関する記述は、複数の報道（2026年12月3〜4日）に基づき、MiniMaxの一次資料は本追記では直接確認していない。

## 追記6（2026年12月27日）: 登録の4時間後、条文の数字が10分の1になった

（2026年12月27日追記）<br/>
GLM-5.4とMiniMax M4は、重みも条文も出していない。追記5に、そう書いた。

そのうち1つが、約束を果たした。

### GLM-5.4 License：100億ドルが、10億ドルになった

発表から30日後の2026年12月23日、Z.aiはGLM-5.4の重みをHugging Faceで公開した。

条文の名は「GLM-5.4 License」。Model as a Serviceの事業を営み、関連会社を含む総収入が連続12ヶ月で一定の額を超える企業は、商用利用の前にZ.AIの安全審査に通らなければならない。仕組みは、GLM-5.3 Licenseと同じである。違うのは、額だった。

リポジトリの履歴をたどると、2つの版の条文が残っている。

| 時刻（2026年12月23日・UTC） | 条文の閾値 |
|---|---|
| 11:21（最初の登録） | 100億ドル |
| 15:32（条文の更新） | **10億ドル** |

最初の版は、GLM-5.3 Licenseと同じ100億ドル。**それが約4時間後に、10分の1に書き換えられていた。**

なぜ書き換えたのか。その説明は、見つけられなかった。誤記を直したのか、条件を変えたのかは分からない。

本章は、条文がないまま公開されたKimi K3から始まった。GLM-5.4が突きつけたのは、その次の問題である。<br/>
**条文はあっても、動く。確かめるべきなのは、条文があるかどうかだけではない。いつの条文か、である。**

### Mistral 5：収入の額を問わない条文

12月17日に公開されたMistral 5 Flashの条文は、「Mistral 5 Ecosystem Open-Weight License」。MITライセンスの修正版をうたっている。

第2条は、次のどちらかに当てはまる企業に、Mistralとの別途の商用契約を求める。

* Model as a Serviceの事業を営んでいる（**収入の額を問わない**）
* 関連会社を含む総収入が、連続12ヶ月で10億ドルを超える（**用途を問わない**）

例外は、2つしかない。評価のための一時的な社内利用と、Mistralの公式製品を通じた利用である。Kimi K3 Licenseは、社内利用を条件から外していた。Mistral 5の条文では、売上10億ドルを超える企業は、社内で使うだけでも契約がいる。

線を引く国は、中国と米国に、欧州が加わった。**閾値つきの公開は、もう特定の国のやり方ではない。**

### 寛容さと能力の逆相関は、首位だけになった

| | ライセンス | 別途の契約・審査が必要になる条件 | Intelligence Index（v5.1.1） |
|---|---|---|---|
| Kimi K3.1 Pro | Kimi K3.1-Pro License | MaaSで総収入2,000万ドル超 | 43 |
| **DeepSeek V4.1 Flash 1214** | **MIT** | **なし** | **40** |
| GLM-5.4 | GLM-5.4 License | MaaSで総収入10億ドル超（安全審査） | 37 |
| Mistral 5 Flash | Mistral 5 Ecosystem Open-Weight License | MaaSはすべて／総収入10億ドル超はすべての用途 | 37 |
| Amazon Ergo | Amazon Ergo Open-Weights License | MaaSで総収入2,000万ドル超 | 35 |

※収入は、いずれも関連会社を含む連続12ヶ月の額。MaaSはModel as a Serviceの略。

追記5では、上位の2つがどちらも2,000万ドルの線を引いていた。今回、2位に入ったのは、条件のないMITのモデルである。条件をつけた3つのモデルより、点数が高い。

**「高性能なほど条件が厳しい」と言えるのは、もう首位の1つだけだ。** しかも、その差は3点しかない。

### 時間の壁：一つ解けて、一つ増えた

| | 発表 | 重みの公開 | かかった日数 |
|---|---|---|---|
| Kimi K3 | 7月17日 | 7月27日 | 10日 |
| GLM-5.3 | 8月14日 | 8月27日 | 13日 |
| Kimi K3.1 Pro | 10月23日 | 11月4日 | 12日 |
| GLM-5.4 | 11月23日 | 12月23日 | **30日** |
| MiniMax M4 | 12月3日 | 未公開 | 24日が経過 |
| Kimi K3.2 Flash | 12月22日 | 未公開 | 5日が経過 |

MiniMax M4のGitHubには、いまも「We will release the weights soon（重みは近く公開する）」とある。Hugging Faceに公開のリポジトリはない。<br/>
12月22日に発表されたKimi K3.2 Flashも同じだ。Moonshotは、重みを「in the coming weeks（今後数週間で）」公開すると書く。日付も条文もない。

Artificial Analysisの表示では、Kimi K3.2 Flashが44、MiniMax M4が43。いま手に入るオープンウェイトの首位は、43である。

**首位と同点か、それを上回る2つのモデルが、「公開する」と言われたまま、まだ手に入らない。**

### 四つのうち、揃ったもの

GLM-5.4とMistral 5 Flashについて、4つの条件を確かめておく。

* 重みの配布：**揃った**（GLM-5.4 約780GB／Mistral 5 Flash 約258GB）
* 実行できる資源：Mistral 5 Flashは**開発元が書いた**（H100なら8基）。GLM-5.4は、開発元が示した必要メモリを確認できなかった
* 使ってよい条件：**揃った**（いずれも条文を確認した）
* 再現できる材料：本追記では確認していない

MiniMax M4とKimi K3.2 Flashは、まだ1つもそろっていない。

※GLM-5.4 Licenseの二つの版は、Hugging Faceのコミット履歴（cd20088とe123c58）のLICENSEファイルを突き合わせて確認した。違いは、英語と中国語の閾値の額だけだった。最初の登録の時刻は、リポジトリが一般に見えるようになった時刻とは限らない。GLM-5.3の重みの公開は、追記3の記録（8月27日〜28日）の早いほうで数えた。経過日数は12月27日時点である。

### 参考文献

1. Vals AI「Kimi K3」（**License type: Proprietary — contact us to get access**）
   <https://www.vals.ai/models/kimi_kimi-k3>
2. Artificial Analysis「Kimi K3」（**weights not publicly available**）
   <https://artificialanalysis.ai/models/kimi-k3>
3. Moonshot AI「Kimi-K2 LICENSE」（Modified MIT／MAU 1億人超または月商2,000万ドル超で帰属表示義務）
   <https://github.com/moonshotai/Kimi-K2/blob/main/LICENSE>
4. OpenAI「Introducing gpt-oss」（Apache 2.0）
   <https://openai.com/index/introducing-gpt-oss/>
5. Artificial Analysis「Llama 4 Maverick」（Llama 4 Community License／Index 14）
   <https://artificialanalysis.ai/models/llama-4-maverick>
6. The White House「Promoting Advanced Artificial Intelligence Innovation and Security」（2026年6月2日・発効後60日＝2026年8月1日前後に基準策定）
   <https://www.whitehouse.gov/presidential-actions/2026/06/promoting-advanced-artificial-intelligence-innovation-and-security/>
7. European Commission「Guidelines for providers of general-purpose AI models」（GPAI義務は2025年8月2日適用開始／**2026年8月2日から執行権限が発効**）
   <https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers>
8. Moonshot AI「moonshotai/Kimi-K3」Hugging Face 公式モデルカード（**Both the code repository and the model weights are released under the Kimi K3 License**）
   <https://huggingface.co/moonshotai/Kimi-K3>
9. 竹元かつみ「Fable 5に迫る『Kimi K3』オープンウェイト版が公開。MXFP4形式で1.56TB」PC Watch（2026年7月28日・Modified MITではなくKimi K3 License／Model as a Service事業で連続12ヶ月総収入2,000万ドル超は個別契約／MAU1億超または月商2,000万ドル超はUI表示義務）
   <https://pc.watch.impress.co.jp/docs/news/2128308.html>
10. Z.AI DEVELOPER DOCUMENT「GLM-5.3 - Overview」（API "coming soon"／CyberGym 84.5%／ExploitBench 24.4%→54.4%／ライセンスに関する記述なし）
   <https://docs.z.ai/guides/llm/glm-5.3>
11. Z.ai「GLM-5.2」Hugging Face 公式モデルカード（MIT License／閾値条項なし）
   <https://huggingface.co/zai-org/GLM-5.2>
12. Nathan Lambert（Interconnects）「GLM-5.3: How Chinese labs keep stride with the frontier」（2026年8月14日・段階的リリースに関するZ.ai声明の引用）
   <https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride>

（2026年10月18日追記）<br/>
13. Z.ai「GLM-5.3 License」（Hugging Face zai-org/GLM-5.3 内 LICENSE／Model as a Service運営者で本人と関連会社の合算収入が連続12ヶ月で100億ドル超の場合、商用利用前にZ.AIの安全審査／審査の範囲と方法はZ.AIが決定／MAU条項なし）
   <https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE>
14. DeepSeek「deepseek-ai/DeepSeek-V4.1-Flash」Hugging Face 公式モデルカード（**This repository and the model weights are licensed under the MIT License**／初回コミット2026年9月10日）
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
15. DeepSeek「deepseek-ai/DeepSeek-V4.1-Flash-1017」Hugging Face 公式モデルカード（MIT License／初回コミット2026年10月17日）
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>
16. Artificial Analysis「GLM-5.3」（**Open weights model**／License: GLM-5.3 License／753B total・40B active、2026年10月18日閲覧）
   <https://artificialanalysis.ai/models/glm-5-3>

（2026年10月19日追記）<br/>
17. Meta「Muse Model License」（Hugging Face meta-models/Muse-Spark-Open-816B-A42B 内 LICENSE.md・2026年10月15日／第2条 "Built with Muse Spark Open" の表示義務／第3条 Model as a Serviceで本人と関連会社の総収入が連続12ヶ月で2,000万ドル超の場合、Metaへの通知と別途の書面契約／派生物の定義に出力を使った学習・蒸留を含む／Usage Policy（別紙A）／MAU条項なし）
   <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B/blob/main/LICENSE.md>
18. Artificial Analysis「Muse Spark Open」「gpt-oss-120b」（License: Muse Model License／Intelligence Index v4.3.2：Muse Spark Open（Xhigh）39・gpt-oss-120b（High）12、2026年10月19日閲覧）
   <https://artificialanalysis.ai/models/muse-spark-open>
   <https://artificialanalysis.ai/models/gpt-oss-120b>
19. Nathan Lambert（Interconnects）「Meta shakes up the frontiers, open and closed」（2026年10月17日・閾値を「事業全体で月2,000万ドル超」と紹介）
   <https://www.interconnects.ai/p/meta-shakes-up-the-frontiers-open>

（2026年12月5日追記）<br/>
20. Moonshot AI「Kimi K3.1-Pro License」（Hugging Face moonshotai/Kimi-K3.1-Pro 内 LICENSE・3,069文字／モデル名を除きKimi K3 Licenseと同一の本文／第4条 社内利用とMoonshot公式製品・認定推論パートナー経由の利用を除外）
    <https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE>
21. Amazon「Amazon Ergo Open-Weights License」（Hugging Face Amazon-FMR/Ergo 内 LICENSE.md／第3条 Model as a Serviceで本人と関連会社の総収入が連続12ヶ月で2,000万ドル超の場合、Amazonとの別途の書面契約／第4条 学習データの逆算・再構成の禁止／Acceptable Use Policy（別紙A・2026年12月1日付））
    <https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md>
22. Z.ai「GLM-5.4: Toward Generalized Coding with Our First Loop Transformer」（2026年11月23日・"We plan to open-source the model weights responsibly after completing necessary safety hardening"／API (Coming Soon)）
    <https://z.ai/blog/glm-5.4>
23. Artificial Analysis「GLM-5.4」「MiniMax-M4」（いずれもProprietary model・Released December 2026／Intelligence Index v5.0.2：GLM-5.4 42／MiniMax-M4 47、2026年12月5日閲覧）
    <https://artificialanalysis.ai/models/glm-5-4>
    <https://artificialanalysis.ai/models/minimax-m4>
24. VibeLeaderboard「MiniMax launches 2.74T-parameter M4 model, open weights still pending」（2026年12月3日・"open weights to follow"、日付なし）
    <https://www.vibeleaderboard.ai/articles/minimax-m4-release-20261203>
25. Digital Applied「MiniMax M4: Price, Benchmarks, Access and Open Weights」（2026年12月4日時点でリポジトリに重みとライセンスファイルなし）
    <https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights>

（2026年12月27日追記）<br/>
26. Z.ai「GLM-5.4 License」（Hugging Face zai-org/GLM-5.4 内 LICENSE／最初の登録（cd20088）は100億ドル、更新後（e123c58）は10億ドル／Model as a Serviceで関連会社を含む総収入が連続12ヶ月で閾値を超える場合、商用利用の前にZ.AIの安全審査、2026年12月28日取得）
    <https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE>
    <https://huggingface.co/zai-org/GLM-5.4/commits/main>
27. Mistral AI「Mistral 5 Ecosystem Open-Weight License」（Hugging Face mistralai/NemoChonk-Flash-422B-A24B-Preview 内 LICENSE.md／第2条 Model as a Serviceの事業者、または関連会社を含む総収入が連続12ヶ月で10億ドル超の企業は、別途の商用契約／第3条 評価目的の一時的な社内利用と、公式製品経由の利用を除外、2026年12月28日取得）
    <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md>
28. MiniMax「MiniMax-M4」GitHub（"We will release the weights soon."／最終更新2026年12月4日、2026年12月28日取得）
    <https://github.com/MiniMax-AI/MiniMax-M4>
29. Moonshot AI「Kimi K3.2 Flash Tech Blog」（"We'll roll out API access and open the model weights in the coming weeks."）
    <https://www.kimi.com/en/blog/kimi-k3-2-flash>
30. Artificial Analysis「Kimi K3.2 Flash」「MiniMax-M4」（いずれもProprietary model／Intelligence Index v5.1.1：Kimi K3.2 Flash 44／MiniMax-M4 43、2026年12月28日閲覧）
    <https://artificialanalysis.ai/models/kimi-k3-2-flash>
    <https://artificialanalysis.ai/models/minimax-m4>

※K3の正式ライセンス全文・再配布条件・軍事利用制限・修正版公開義務は、本書の調査時点（2026年7月18日）では確認できなかった。「Modified MIT」とする報道は存在するが、確認できたのはK2系の条文のみである。

<br/>

---

# 第5章: 賢さが売り物でなくなった日

性能のプレミアムは崩れた。オープンウェイトは、フロンティアの数ヶ月後ろまで迫っている。推論価格は、Epoch AIの推計で**年9倍から900倍、中央値で年50倍**のペースで下がり続けている。

では、プロプライエタリのAIラボは、もう終わりなのか。

**データは、それを支持していない。**

## 470億ドルは、賢さの対価ではない

Anthropicの公式開示を、時系列で追ってみよう。

* **2026年2月12日**：Series Gで300億ドルを調達、ポストマネー評価額3,800億ドル。**run-rate revenue 140億ドル**。成長の主因は「enterprises and developers」と明記
* **同日**：**Claude Code単体でrun-rate 25億ドル**。しかも**その過半がエンタープライズ**
* **2026年4月16日**：2025年末の約90億ドルから、**300億ドル超**へ。年間100万ドル超の顧客は500社超から**1,000社超**へ
* **2026年5月28日**：Series Hで650億ドルを調達、ポストマネー評価額9,650億ドル。**run-rate 470億ドル**を突破

OpenAIも、似た構造を明かしている（2026年3月31日）。月商20億ドル。週次アクティブ9億人。サブスクリプション加入者5,000万人超。そして、**企業売上が全体の40%を超えた**。同社は、企業部門が2026年末には消費者部門に並ぶ見込みだと公式に述べている。

これらはすべて、[当事者]の開示である。第三者の監査を経た財務諸表ではない。それでも、この一次資料から確実に読み取れることが、少なくとも1つある。

**AIラボの収益の中心は、もう「最も賢いモデルへのアクセス」ではない。**

エンタープライズ導入。開発者のワークフロー。クラウド配備。営業と統合支援。収益は、そこから生まれている。Claude Codeは独立した25億ドルの収益柱に育ち、その過半は企業契約が占める。売れているのは、賢さではない。**賢さを業務に埋め込む仕組み**なのだ。

## エンタープライズは、まだclosedを選んでいる

Menlo Venturesの調査（2025年12月9日）によれば、エンタープライズのLLM支出シェアは、**Anthropic 40%、OpenAI 27%、Google 21%、オープンソース系 11%** である。

ここは正確に見ておきたい。Menloはベンチャーキャピタルであり、[利害関係者]だ。AI企業に投資している主体が出した市場推計を、独立した一次情報として扱ってはならない。

それでも、この数字は、OpenAIとAnthropicの一次開示とかみ合っている。企業向けの売上が伸び、大口の企業顧客が倍増し、企業がClaude Codeに金を払っている。その裏で、**企業の支出の89%がclosed側に向かっている**。この構図に、矛盾はない。

なぜ、closedが選ばれるのか。Menloの報告は、その理由にも触れている。ITやデータサイエンスのような業務領域では、reliability（信頼性）とdeep integrations（深い統合）が、speedより重視されるのだという。

プレミアムの根拠は、「一番賢いから」ではなくなった。「社内導入が楽で、信頼でき、監査に耐えるから」へと移った可能性が高い。

## だが、その「信頼性プレミアム」は、測られていない

ここで、立ち止まらなければならない。

「信頼性」「安全性認証」「統合支援」は、平均して何%の価格差を正当化するのか。**それを直接測った独立研究は、本書の調査では見つからなかった。**

あるのは、[利害関係者]の市場推計と、[当事者]の自己申告だけだ。「信頼性プレミアム」は、いま最も広く語られ、最も測られていない概念の1つである。

因果についても、同じことが言える。推論価格が下がったのは事実だ（Epoch AI・[独立一次]）。競争が激しくなったのも事実だ。だが、「Kimi K3やDeepSeekの登場が、直接OpenAIやAnthropicの値付けを下げた」と独立に突き止めた研究は、存在しない。

価格は下がった。競争は激しい。そして、**何がどれだけ効いたのかは、まだ解明されていない。** 言えるのは、ここまでである。

```mermaid
graph LR
    A["賢さ<br/>──────<br/>性能プレミアム<br/>コモディティ化"] -->|"価値が流出"| B{"どこへ行ったのか"}
    B --> C["エンタープライズ統合<br/>──────<br/>Anthropic 顧客1,000社超<br/>OpenAI 企業売上40%超<br/>[当事者・実証強]"]
    B --> D["開発者ワークフロー<br/>──────<br/>Claude Code 25億ドル<br/>過半がエンタープライズ<br/>[当事者・実証強]"]
    B --> E["信頼性プレミアム<br/>──────<br/>価格差の正当化度合いを<br/>測った独立研究は存在しない<br/>[未測定・空白]"]
    B --> F["消費者プラットフォーム<br/>──────<br/>OpenAI 週次9億人<br/>サブスク5,000万人超<br/>[当事者・実証強]"]

    style A fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

図の中で最も白いノードが、最も実証の薄い箇所だ。<br/>
**この産業が最も頼りにしている前提が、最も測られていないのである。**

## オープンでありながら、高く売る

もう1つ、興味深い交差がある。

Kimi K3は、入力$3／出力$15で売られている。Claude Sonnet級の価格帯である。一方のDeepSeek V4 Proは、入力$0.435／出力$0.87。約7〜17分の1だ。それでいて、どちらも「オープンウェイト」を名乗っている。

同じ週、Anthropicは最上位モデルを従量課金へ移した。**プロプライエタリは定額の終わりへ向かい、オープンウェイトは有料APIへ向かう。** 両者は、価格という一点で交差している。

この構造を最もはっきりと採っているのが、欧州のMistralである。Mistral Medium 3.5は、2026年4月28日の時点で、公式ドキュメントに**Modified MITのオープンウェイト**と記されている。その一方で、同社はプロプライエタリAPIとLe Chat Enterpriseも運営している。

オープンからクローズドへ、一方向に転じたのではない。**最初から、両方を同時に持つ設計なのだ。**

K3の価格が物語っているのも、同じ構造である。オープン化は、マインドシェアを獲得するための手段。収益は、ホスティング環境で回収する。重みを配ることと、金を取ることは、矛盾しない。

## 崩壊しない。だが、売り物が変わる

本章の結論は、2つの否定で言い表せる。

**「プロプライエタリは崩壊する」。データは支持しない。**<br/>
Anthropicのrun-rateは470億ドル、年間100万ドル超の顧客は1,000社を超える。OpenAIは月商20億ドル。エンタープライズ支出の89%は、いまもclosed側にある（[利害関係者]の推計だが、一次開示とかみ合う）。

**「何も変わらない」。データは、もっと支持しない。**<br/>
推論価格は、中央値で年50倍のペースで下がっている。オープンウェイトは、フロンティアの4ヶ月後ろまで来た。そして企業自身が、賢さではなく統合と信頼性を売っていると明かしている。

起きるのは、崩壊ではない。**閉じたモデルが売るものが、能力から運用保証へと変わるのだ。**

次章では、この転換をめぐる最大の争点に踏み込む。<br/>
**中国勢の性能は、盗まれたものなのか。**

## 追記（2026年12月27日）: 課金の入口が、条文に書かれた

（2026年12月27日追記）<br/>
オープンとクローズドを、最初から同時に持つ設計。本章がその例に挙げたのが、Mistralだった。重みを配って名前を広め、収益は自社のホスティングで回収する。そういう構造である。

2026年12月17日に公開されたMistral 5の条文は、その構造を文章にしていた。第2条は、このモデルを他社に提供する事業者に、収入の額を問わず、別途の商用契約を求める。第3条は、Mistralの公式製品を通じた利用を、その条件から外している。

重みは、誰でもダウンロードできる。だが、それを売る商売をするには、Mistralと契約するしかない。<br/>
**重みは配る。売る権利は、手元に残す。**

本章が価格から読み取った構造は、条文の言葉になったのである。

※条文の全体は、第4章の追記6に記した。この条文がMistralの収益にどれだけ効いたかを示す数字は、確認していない。

### 参考文献

1. Anthropic「Anthropic raises $30 billion in Series G funding at $380 billion post-money valuation」（2026年2月12日・run-rate 140億ドル／Claude Code run-rate 25億ドル・過半がエンタープライズ／成長はenterprises and developers主導）
   <https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation>
2. Anthropic「Anthropic expands partnership with Google and Broadcom for multiple gigawatts of next-generation compute」（2026年4月16日・2025年末約90億→300億ドル超／100万ドル超顧客500社超→1,000社超）
   <https://www.anthropic.com/news/google-broadcom-partnership-compute>
3. Anthropic「Anthropic raises $65B in Series H funding at $965B post-money valuation」（2026年5月28日・**run-rate 470億ドル**）
   <https://www.anthropic.com/news/series-h>
4. OpenAI「OpenAI raises $122 billion to accelerate the next phase of AI」（2026年3月31日・月商20億ドル／週次9億人／サブスク5,000万人超／**企業売上40%超**／2026年末に消費者と並ぶ見込み）
   <https://openai.com/index/accelerating-the-next-phase-ai/>
5. Menlo Ventures「2025: The State of Generative AI in the Enterprise」（2025年12月9日・Anthropic 40%／OpenAI 27%／Google 21%／**open-source 11%**／reliabilityとdeep integrationsがspeedより重要）※[利害関係者]
   <https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/>
6. Epoch AI「LLM inference prices have fallen rapidly but unequally across tasks」（2025年3月12日・**年9倍〜900倍下落／中央値50倍/年**／2024年以降加速）
   <https://epoch.ai/data-insights/llm-inference-price-trends>
7. Mistral AI「Mistral Medium 3.5 – Model Card」（2026年4月28日・**Modified MITのopen weights**）
   <https://docs.mistral.ai/models/model-cards/mistral-medium-3-5-26-04>
8. Mistral AI「Medium is the new large.」（プロプライエタリAPI／Le Chat Enterpriseの並行運営）
   <https://mistral.ai/news/mistral-medium-3/>

（2026年12月27日追記）<br/>
9. Mistral AI「Mistral 5 Ecosystem Open-Weight License」（第2条・第3条、2026年12月28日取得）
   <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md>

※OpenAI・Anthropicとも、API／サブスクリプション／エンタープライズ契約の厳密な三分割比率は開示していない。「信頼性プレミアムが何%の価格差を正当化するか」を直接測定した独立研究も、本調査では発見できなかった。

<br/>

---

# 第6章: 蒸留という、証明されていない告発

中国のオープンウェイトは、なぜ数ヶ月の差にまでフロンティアに追いついたのか。いま、この問いに対する最も強力な説明が1つある。

**盗んだからだ、というものである。**

## 24,000のアカウントと、1,600万回

2026年、Anthropicは公式に告発した。DeepSeek、Moonshot、MiniMaxが、**約24,000の不正アカウント**を通じて**1,600万回を超えるやり取り**を行い、Claudeの推論能力を抽出（蒸留）した、と。

これに先立つ2025年1月には、OpenAIも動いていた。DeepSeekが自社の出力を学習に使った証拠を見たと、Financial Timesに語っている。

Anthropicの主張には、技術的な傍証も添えられている。難読化されたルーターを経由したアクセス。連鎖的推論（Chain-of-Thought）と、安全性フィルタを回避するロジックの大規模な抽出。そして、出力の類似性。

言わんとすることは、明らかだ。<br/>
**「数百万ドルでフロンティア級モデルを作った」という中国勢の神話は、米国企業が数百億ドルを投じたR&Dへのタダ乗りの結果だ、というのである。**

## その告発は、独立に検証されていない

ここで、本書の分類が効いてくる。

Anthropicの主張は、[当事者]のものである。24,000という数字も、1,600万回という数字も、**Anthropicが自社のログから割り出し、自社で公表した**。第三者がこれを検証した記録は、本書の調査では見つからなかった。

そして、もっと重要なことがある。**Moonshotの側からの公式な反論文書も、見つからなかったのだ。** 独立した3つの調査ラインが、そろって同じ結論に行き着いた。技術的なデータに基づく中国勢の公式反証は、存在しない。

整理すると、こうなる。

* 告発側：主張あり、限定的な証拠の公開あり、[当事者]
* 被告発側：**沈黙**
* 独立検証：**存在しない**

**これは、事件ではない。まだ、主張である。**

## Epoch AIすら、測れていない

もう1つ、決定的な空白がある。

**蒸留は、性能向上のどれだけを説明するのか。**

中国勢の性能のうち、極限まで高めた疎性やKimi Delta Attentionといった独自のアーキテクチャ改良がもたらしたものは、どれだけなのか。米国モデルからの抽出に頼っている部分は、どれだけなのか。それを定量的に分けてみせた研究は、存在しない。

些細な空白ではない。これが分からないかぎり、「オープンウェイトを規制すべきか」という政策論争の前提そのものが、宙に浮いてしまうからだ。

「DeepSeekは550万ドルで学習した」という低コスト神話にも、独立した監査は存在しない。ゼロからの学習にいくらかかったのか。それを客観的に証明する一次データは、どこにもないのである。

## 教師が強ければ、生徒は賢くなるのか

寄与の大きさが測られていない。この空白は、実はもう一段深い。

**そもそも、蒸留がなぜ効くのか。そのメカニズム自体が、解明されていないのだ。**

2026年7月22日、InterconnectsでNathan LambertとFlorian Brandが、この論点に正面から切り込んだ。きっかけを作ったのは、テック業界で最も読まれるブログの1つ、StratecheryのBen Thompsonである。

RL（強化学習）が学習の主軸になるほど、蒸留の効果はむしろ増している。トンプソンは、そう論じた。中国のラボは、RLの採点役（グレーダー）として、Fable 5やGPT-5.6のような最強モデルを使っているのではないか、と。

Lambertは、これをはっきりと否定する。理由は、技術的で具体的だ。

第一に、規模が大きすぎる。大規模なRLは、数百万から数千万回のロールアウトを伴う。Thinking Machinesが公開した数値では、最終的なRL runで2,000万〜4,000万規模にのぼる。これをFable 5やGPT-5.6のAPIに採点させれば、費用は現実離れした水準になる。しかも、これらのモデルは比較的遅く、時間のボトルネックになる。そこまでしても、自前で調整した採点モデルを上回る保証すらない。

第二に、蒸留が実際に効くのは、**SFT（教師ありファインチューニング）の段階**である。推論トークンとツール呼び出しを抽出できれば、質の高いSFTデータになる。モデルが「私はClaudeです」と答えてしまうのも、この段階で人格が形づくられるからだ。だが、能力の核が作られるのはRLの段階であり、金と計算が投じられるのもそこである。

そして第三の理由が、決定的だ。

**「最も強いモデルが、最も良い教師である」という命題は、研究文献で確認されていない。**

Lambertによれば、多くの研究者が、同じ問いを何度も検証してきた。それでも、性能で最強のモデルがその領域で最良の教師になる、という結果は得られていない。現に、最先端のオープンなSFTデータセットは、QwQ-32Bという旧世代の推論モデルの上に作られている。GLM-5.2から生成したデータでSFTをしても、なぜ改善しないのか。その理由を、誰も説明できていない。

Lambertは、さらに踏み込む。仮に、ClaudeやGeminiの推論トレースを自由に取り出せる魔法のAPIがあったとしよう。それでOLMoをファインチューニングすれば、賢くなるのか。**自分にも分からない**、と彼は言う。最も未解明な研究上の問いの1つだ、とも。

この告白の重みを、正確に受け止めたい。語っているのは、オープンモデルの学習手法を専門とし、自らモデルを訓練している研究者である。その人物が、蒸留の効果を定量できないどころか、**効くかどうかすら断定できない**と言っているのだ。

Brandは、この議論を1つの反証に凝縮してみせた。もし中国勢の性能が蒸留だけで説明できるのなら、同じデータを使って、誰でもGLMやKimi K3に追いつけるはずだ。だが、そうはなっていない。

前節では、蒸留の寄与度を分解した研究が存在しないと書いた。事態は、それより深刻である。<br/>
**寄与度が測られていないのではない。何がどう寄与するのかという理論そのものが、まだ無いのだ。**

その上に、制度が築かれようとしている。

## 立場は、1年で反転した

Dario Amodeiの発言を、時系列でたどってみよう。

2023年7月の米上院での証言以来、Amodeiは、オープンソースAIの危険性を一貫して警告してきたと広く伝えられている。（※ただし本書の調査では、この証言の逐語を一次資料で確認できていない。確認できたのは、複数の二次的な言及だけである。**ここは断定を避ける。**）

一次資料で確認できるのは、2026年のエッセイ『The Adolescence of Technology』である。そこでAmodeiは、チップの輸出管理について「great example ... mostly just work（好例だ……おおむね機能している）」と記した。**規制は効く、という立場だ。**

そして2026年、Anthropicは蒸留攻撃を公表し、規制の強化を訴える側に立った。

## regulatory capture という批判

この構図に、独立系の研究者たちが猛烈に反発している。

2026年7月12日、InterconnectsのNathan Lambertは、こう論じた。オープンモデルの禁止は安全をもたらさず、善意の側だけを損なう。蒸留論争は**偽の問題**であり、その正体は、**Anthropic主導のregulatory capture**（規制の虜）だ、と。

彼らの言い分は、こうである。APIの利用規約違反は、あくまでサービス上の問題だ。それを根拠に、オープンウェイトモデル全体を法で規制しようとするのは、安価な代替手段をつぶし、自社の高額なAPI収益を守るための政治活動にすぎない。

では、この批判は立証されているのか。

**されていない。**

OpenAIとAnthropicは、2024年3月にNTIAへ公式コメントを提出した。その中で、両社はオープンウェイトのCBRN・サイバー攻撃リスクを指摘し、厳格な安全性テストを求めている。ここまでは確認できる。だが、「競合を締め出すためのcaptureだ」と断定できるだけの一次証拠、たとえば資金の流れや、内部で草案を要求した文書は、見つからなかった。

```mermaid
graph TD
    A["蒸留論争<br/>──────<br/>中国勢はなぜ数ヶ月で追いついたのか"] --> B["告発側<br/>──────<br/>Anthropic: 24,000不正アカウント<br/>1,600万回超のやり取り<br/>OpenAI: DeepSeekが出力を使用<br/>[当事者]"]
    A --> C["批判側<br/>──────<br/>Lambert: 偽の問題<br/>regulatory capture<br/>[言説]"]
    A --> D{"独立検証<br/>──────<br/>存在しない"}
    B -.->|"第三者による<br/>全容検証なし"| D
    C -.->|"資金の流れ・内部文書<br/>などの一次証拠なし"| D
    E["被告発側<br/>──────<br/>Moonshot・DeepSeek・MiniMax<br/>公式な技術的反証: 発見できず"] -.-> D
    D --> F["政策議論の前提が<br/>宙に浮いている<br/>──────<br/>蒸留の寄与度は<br/>誰も定量化していない"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style D fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## 断じない、という判断

本書は、どちらが正しいかを断じない。**断じられるだけの独立データが、存在しないからだ。**

中立を気取っているのではない。むしろ逆で、これは最も強い主張である。

一方には、自社のログを根拠に告発する、世界最高水準のAI企業がいる。他方には、その告発の動機を疑う独立研究者がいる。そして真ん中には、**誰も測っていない空白がある。**

その空白の上で、政策が決まろうとしている。8月1日、米国のフレームワークが具体化する。<br/>
**証明されていない告発が、証明されないまま、制度の根拠になっていく。**

これが、特権的なオープンの第三の顔、**証拠の壁**である。

次章では、その制度そのものを見ていく。

## 追記（2026年9月25日）: 推計は出た。測定はまだない

（2026年9月25日追記）<br/>
蒸留の効果を定量できないどころか、効くかどうかすら断定できない。本章は、Lambertの言葉をそう伝えた。

そのLambertが2026年9月、米議会向けの説明で、蒸留の寄与を推計値で示した。AnthropicやOpenAIが、本人確認（KYC）の仕組みなどで蒸留を完全に防いだとしよう。それでも、米国の最強モデルと中国のオープンウェイトモデルの差は、**1〜2ヶ月しか広がらない**、というのである。蒸留が最も効くのは新しい領域だが、万能に強い最終モデルをたやすく作れるものではない、とも述べている。

これで本章の結論が覆るわけではない。示されたのは研究者の**推計**であり、寄与度を分解した独立の**測定**ではないからだ。

だが、論争の構図は変わった。告発する側は、蒸留こそが中国勢の性能を支えていると訴える。一方、蒸留を最も深く論じてきた研究者は、その寄与を**1〜2ヶ月**と見積もった。

**証拠の壁は、まだ立っている。だが、その高さを見積もる数字が、議会の場に出されたのである。**

## 追記2（2026年12月5日）: 告発する者は増えた。検証した者は、まだいない

（2026年12月5日追記）<br/>
蒸留を最も深く論じてきた研究者は、その寄与を1〜2ヶ月と見積もった。追記1に、そう記した。

その同じ9月、告発の側に、2つの文書が加わっていた。

### 政府が、名指しした

2026年9月8日、米国家安全保障局（NSA）、サイバーセキュリティ・インフラストラクチャー安全保障庁（CISA）、連邦捜査局（FBI）が、共同勧告AA26-251Aを出した。

複数の要約によれば、勧告はDeepSeek、Moonshot AI、Alibaba、MiniMax、StepFun、Z.AIの6社を名指しし、遅くとも2024年末から、米国のフロンティアモデルに対して「産業規模」の蒸留を行ってきたと主張している。疑わしいアカウントには、通知せずに品質を落とした応答を返す。そんな対処まで、提供者に勧めているという。

本章は、告発の主体を[当事者]、つまり告発する企業に分類してきた。<br/>
**その告発の主体が、企業から政府に広がった。**

### 「蒸留」とは別の告発が、出てきた

2026年9月10日、Anthropicは脅威インテリジェンス報告書「Detecting and countering misuse of AI: September 2026」を公開した。蒸留の章は、中国のラボによる複数の作戦を挙げている。Moonshotについての記述は、こうだ。

* 10日間で、顧客のリクエスト**約30万件**をAnthropicへ中継した。その大半はOpusに送られた
* 中継には、**5,380の不正アカウント**からなるプロキシ網が使われ、その多くはシンガポールと日本にあるように見えた
* 2026年5月から7月にかけてMoonshotに帰属する蒸留攻撃は、**2,300万回を超える**やり取りに上る

さらに報告書は、Moonshotが顧客のリクエストをKimiで処理せずにClaudeへ送り、Claudeの応答を顧客に見せていた、とも主張している。出力を集めて学習に使うという、狭い意味の蒸留とは別の告発である。<br/>
**「Kimiの答えが、Claudeの答えだった」というのだ。**

同じ報告書によれば、やり取りの回数は、Alibabaが5月から7月に1億5,100万回超、DeepSeekが7月の14日間に1,210万回超、Z.ai（Zhipu）が6月から7月の17日間に340万回超。約24,000アカウント・1,600万回超だった2月の告発から、桁が1つ上がった。

### 反証は、データを伴わなかった

報道によれば、Moonshotは9月12日に声明を出した。従業員が連行されたという噂を「完全な捏造」とし、公安当局に届け出たという。ただし、ある解説は、この声明がAnthropicの主張そのものには触れていないと指摘している。<br/>
VOA（2026年12月3日）は、Moonshotが中国メディアに対し、Kimi K3の改善はアーキテクチャの変更によるもので、蒸留によるものではないと否定したと伝えている。

本章の末尾に記した4つの空白を、もう一度確かめておこう。

* ①告発を第三者が検証した記録：**発見できなかった**
* ②技術的データに基づく公式反証：否定の発言は報じられたが、**データは示されていない**
* ③蒸留が性能向上に占める寄与度の定量分解：**発見できなかった**（追記1の推計のみ）
* ④DeepSeekの学習費用の独立監査：発見できなかった

11月20日、米下院の国土安全保障委員会と中国特別委員会が共同報告書を出し、蒸留のためのプロキシ網に民事・刑事の罰則を設けるよう勧告した。告発は、立法の言葉になり始めている。

告発の数は増えた。告発の主体も、企業から政府に広がった。<br/>
**だが、証拠の壁を越えた者は、まだいない。**

本書は、ここでも断じない。

※AA26-251Aの記述は、Cloud Security Allianceなどの要約に基づく。CISAの勧告ページは、2026年12月5日に本書の調査環境から取得できなかった。勧告がMoonshotについて具体的に何を述べているかは、本追記では一次資料で確認していない。Anthropicの報告書の数値は、同社の報告書本文で確認した。Moonshotの9月12日の声明は、中国メディアの報道を通じた二次情報である。

## 追記3（2026年12月27日）: 告発に、初めて手続きがついた

（2026年12月27日追記）<br/>
「告発は、立法の言葉になり始めている」。追記2に、そう書いた。その言葉は、1ヶ月あまりで議会を通った。

2026年12月20日に米上院が、21日に下院が331対0で、輸出管理近代化法案（Export Controls Modernization Act of 2026、S. 6088）を可決した。12月27日、トランプ大統領は、署名はしないが成立は妨げないと表明した。報道によれば、2027年1月1日に、署名のないまま成立する見込みである。

この追記の時点では、まだ法律ではない。

### 法案が定める手続き

法案は、蒸留を「モデル抽出攻撃（model extraction attack）」と名づけた。クローズドなモデルの能力を、許可なく、産業規模で引き出す行為を指す。利用規約に沿った学習は、正当な研究の手法として区別されている。

成立すれば、手続きは次の順に進む。

| 期限（成立から） | 行うこと |
|---|---|
| 90日以内 | 大統領が、誰がモデル抽出攻撃をしたか、**どのモデルがそこから生まれたか**を判定する |
| 210日以内 | 判定の結果を議会に報告する |
| 210日以内 | 商務省が、対象の企業を輸出規制リスト（Entity List）に載せるかを決める |
| 期限の定めなし | 商務省が「AIモデル抽出攻撃者リスト」を作り、ウェブサイトで公開する |

公開リストに載るのは、企業だけではない。**モデルの名前も載る。**

### 証拠の壁は、越えられるのか

誰が検証したのか。本章が一貫して問うてきたのは、それである。この法案は、その問いに半分だけ答える。

**前に進む点。** リストに載せる前に、商務省は本人に通知し、証拠の要約を示し、反論の機会を与えなければならない。告発された側が、証拠を見て答える。そんな手続きは、本書が記録してきた告発には、これまで1つもなかった。

**変わらない点。** 判定するのは、米国政府である。その政府は、9月にすでに6社を名指ししている。判定の際に意見を聴く相手には、被害を訴えるモデルの所有者が含まれる。所有者が出した機密情報は、所有者の許可なしに公開されない。<br/>
**告発した側が、判定もする。これは手続きであって、独立した検証ではない。**

追記2で確かめた4つの空白のうち、①の第三者による検証と、②のデータを伴う反証は、今回の調査でも見つからなかった。

リストが公開され、証拠の要約が示されれば、告発の中身を初めて読めるようになるかもしれない。本書は、その時点で追記する。それまでは、断じない。

※法案の記述は、米議会図書館のCongress.govに掲載された、両院を通過した法案の本文（Enrolled Bill）の第6節で確認した。大統領の表明は報道と、本人の投稿の転載で確認した。

### 参考文献

1. Anthropic「Detecting and preventing distillation attacks」（DeepSeek・Moonshot・MiniMaxによる約24,000の不正アカウント／1,600万回超のやり取り）※[当事者]
   <https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks>
2. Forbes「OpenAI Believes DeepSeek 'Distilled' Its Data For Training」（2025年1月29日）
   <https://www.forbes.com/sites/siladityaray/2025/01/29/openai-believes-deepseek-distilled-its-data-for-training-heres-what-to-know-about-the-technique/>
3. Dario Amodei「The Adolescence of Technology」（2026年・チップ輸出管理は "a great example … mostly just work"）
   <https://darioamodei.com/essay/the-adolescence-of-technology>
4. Nathan Lambert（Interconnects）「6 Months to Live for Open Models」（2026年7月12日・オープンモデル禁止は善意の側だけを損なう／蒸留論争＝regulatory capture）
5. Nathan Lambert & Florian Brand（Interconnects）「Open models recap: more on Kimi K3, Qwen 3.8, Xi's WAIC speech, distillation, the open-closed gap, and what's next」（2026年7月22日・RL段階の蒸留は費用と速度の両面で非現実的／最強モデルが最良の教師であることは文献で未確認／最先端オープンSFTデータセットはQwQ-32Bベース）
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>
6. Paddo「Distillation Is Not Scraping: Why the Internet's Favourite Take Is Wrong」（2026年7月）
   <https://paddo.dev/blog/distillation-is-not-scraping/>
7. OpenAI「OpenAI's comment to the NTIA on open model weights」（2024年3月提出）
   <https://openai.com/global-affairs/openai-s-comment-to-the-ntia-on-open-model-weights/>
8. Anthropic「Final Anthropic Response to Docket Number NTIA-2023-0009」（2024年3月提出）
   <https://downloads.regulations.gov/NTIA-2023-0009-0233/attachment_1.pdf>
9. Lawfare「Responding to AI Distillation Without Panic」
   <https://www.lawfaremedia.org/article/responding-to-ai-distillation-without-panic>

（2026年9月25日追記）<br/>
10. Nathan Lambert（Interconnects）「The current balance of power in open models」（2026年9月21日・米議会向け説明の準備原稿／蒸留を完全に防いでも、差の拡大は1〜2ヶ月との推計）
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

（2026年12月5日追記）<br/>
11. Anthropic「Detecting and countering misuse of AI: September 2026」（2026年9月10日・対象期間2025年12月〜2026年8月／Moonshot：10日間で約30万件の顧客リクエストを中継、大半はOpus宛、5,380の不正アカウント（多くはシンガポールと日本）、2026年5〜7月で2,300万回超／Alibaba 1億5,100万回超／DeepSeek 14日間で1,210万回超／Z.ai 17日間で340万回超）※[当事者]
    <https://www.anthropic.com/threat-intelligence-report-september-2026>
12. TechCrunch「Anthropic details distillation campaigns from Alibaba, Moonshot AI, and DeepSeek」（2026年9月10日）
    <https://techcrunch.com/2026/09/10/anthropic-details-distillation-campaigns-from-alibaba-moonshot-ai-and-deepseek/>
13. NSA・CISA・FBI「China-Based Artificial Intelligence Companies Conducting Distillation Campaigns Against U.S. AI Companies（AA26-251A）」（2026年9月8日・6社を名指し）※[当事者]・本書は要約を通じて確認
    <https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a>
14. Cloud Security Alliance「CISA Advisory: China's Industrial-Scale AI Distillation Campaign」（2026年9月18日・AA26-251Aの要約／品質を落とした応答の提供を勧告／CSAは主張を独自に検証していない）
    <https://labs.cloudsecurityalliance.org/research/csa-research-note-china-ai-distillation-campaign-20260918-cs/>
15. P.K. Sharma「Anthropic says Kimi users got Claude's answers without being told」（Moonshotの9月12日声明はAnthropicの主張に触れていないとの指摘／第三者の検証は見つからない）
    <https://www.pk-sharma.com/briefing/anthropic-says-moonshot-served-claude-as-kimi>
16. VOA「US curbs on overseas computing could delay flagship Chinese SI models」（2026年12月3日・Moonshotが中国メディアにKimi K3の改善はアーキテクチャの変更によると説明し、蒸留を否定）
    <https://www.voanews.com/a/us-curbs-on-overseas-computing-could-delay-flagship-chinese-si-models-20261203/8230914.html>

（2026年12月27日追記）<br/>
17. U.S. Congress「S.6088 - Export Controls Modernization Act of 2026」（Enrolled Bill・2026年12月21日に大統領へ送付／第6節 モデル抽出攻撃の定義、90日以内の判定、210日以内の報告とEntity Listの決定、AI Model Extraction Attackers Listの公開、掲載前の通知と反論の機会）
    <https://www.congress.gov/bill/119th-congress/senate-bill/6088/text>
18. CNBC「Trump says he will let export-control bill become law without his signature」（2026年12月27日）
    <https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html>
19. Political.org「Trump Won't Sign Chip Export Bill but Will Let It Become Law」（2026年12月27日・2027年1月1日に成立する見込み）
    <https://political.org/2026/12/27/trump-wont-sign-chip-export-bill-but-will-let-it-become-law/>

※本書の調査では、①Anthropicの告発を第三者が検証した記録、②Moonshot・DeepSeek・MiniMaxによる技術的データに基づく公式反証、③蒸留が性能向上に占める寄与度の定量分解、④「DeepSeekは550万ドルで学習した」という主張の独立監査——のいずれも発見できなかった。Amodeiの2023年上院証言については、一次資料での逐語確認ができていないため、内容の断定を避けた。また、Ben Thompsonの主張とLambertの反論は、いずれも公開された言説であり、どちらの立場も実験的に検証されたものではない。本書は、両者の対立そのものが「メカニズムが未解明である」ことの証拠だと位置づけている。

<br/>

---

# 第7章: 審査には、外側がある

2026年6月12日、Claude Fable 5が世界中で使えなくなった。Amazonの報告に基づくサイバーセキュリティ上の懸念から、米国政府の輸出管理指令が発動したのである。

復帰したのは6月30日。Anthropicが「Redeploying Claude Fable 5」を公開したのは、翌7月1日だった。

**約3週間。世界最高性能とされたモデルが、市場から消えた。**

同じころ、OpenAIのGPT-5.6も一般公開が遅れ、政府が承認した限られたパートナーへのプレビューに切り替わっている。

そしてKimi K3は、**1日も止まっていない。**

## 法的には、審査は存在しない

法文を、正確に読んでみよう。

2026年6月2日に署名された米国大統領令（EO 14409）は、2つのことを命じている。発効後**60日以内**に、機密ベンチマークを整備すること。そして、リリースの**最大30日前**に政府がアクセスすることを含む、**任意（voluntary）の枠組み**を設計することである。

ところが、同じ大統領令には、こうも明記されている。

> **"Nothing … shall be construed to authorize … mandatory governmental licensing, preclearance, or permitting"**
> （本令のいかなる規定も、義務的な政府ライセンス、事前許可、または許認可を認めるものと解釈してはならない）

**強制ライセンスは、はっきりと否定されている。** 法文の上では、「公開前に政府の審査を通らなければならない」という制度は、存在しないのだ。

それでも、Fable 5は3週間止まった。GPT-5.6は延期された。

**法文と運用は、別である。**<br/>
私が「見えない審査」と呼んできたのは、この構造だ。誰も承認していない。誰も、従うことを義務づけられていない。**それでも、誰も従わないわけではない。**

## 審査の外側は、法文にすら書かれていない

本章の核心は、ここにある。

EO 14409は、オープンウェイトを明示的に除外していない。対象は "new AI models, including frontier models" の development / publication / release / distribution と読める。つまり、法文の上では、オープンウェイトも射程に入りうる。

だが、実際に止められるのか。

**Fable 5の一時停止が証明したのは、APIモデルであれば政府がキルスイッチを引ける、ということだ。** Anthropicは、自社のサーバーでモデルを動かしている。だから止められる。

では、Kimi K3の重みが7月27日に公開されたら、どうなるか。その瞬間、重みはインターネット上に無数に複製される。**誰のサーバーにもない。誰にも止められない。**

半導体との決定的な違いは、ここにある。物理的なチップは、港で止められる。**重みファイルは、光の速度で国境を越える。**

重みファイルの流通を、輸出管理でどこまで封じ込められるのか。それを数量化した政府や独立機関の研究は、本書の調査では見つからなかった。AISI（英国AI Security Institute）は、オープンモデルの安全装置は「quickly and cheaply（すばやく、安く）」取り除けると評価している。だが、**配布そのものを止められるか、までは評価していない。**

```mermaid
graph LR
    A["EO 14409（2026/6/2）<br/>──────<br/>60日以内に機密ベンチマーク<br/>最大30日前の政府アクセス<br/>ただし任意枠組み"] --> B["法文<br/>──────<br/>『強制ライセンス・事前許可を<br/>認めるものと解釈してはならない』<br/>審査は存在しない"]
    A --> C["運用<br/>──────<br/>Fable 5: 6/12–6/30 停止（約3週間）<br/>GPT-5.6: 一般公開を延期<br/>審査は機能している"]
    B --> D{"見えない審査<br/>──────<br/>誰も承認していない<br/>誰も従わないわけでもない"}
    C --> D
    D --> E["審査の内側<br/>──────<br/>自社サーバーで動くモデル<br/>＝キルスイッチが効く"]
    D --> F["審査の外側<br/>──────<br/>Kimi K3: 停止 0日<br/>重みは光の速度で国境を越える"]
    F --> G["規制は、規制に従う者にしか効かない"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## 善意の側だけが、損なわれる

オープンモデルの禁止は安全をもたらさず、善意の側だけを損なう。Nathan Lambertのこの命題は、ここで実証される。

止められるのは、止められる場所にいる者だけだ。Anthropicは止められた。OpenAIは延期した。**協力した者が、遅れたのである。**

しかも、この構造は予期せぬ結果を生んでいる。制裁のリスクを嫌う米中以外の国や企業が、**外から遮断できないオープンウェイト**へと向かっているのだ。Fable 5が消えた3週間は、AI主権という概念に、これ以上ない説得力を与えてしまった。

「うちの基幹業務が、他国の政府判断で3週間止まるのか」。この問いに、いま「止まらない」と答えられるのは、オープンウェイトだけである。

そして2026年7月、この構造は、さらに具体的な形で現れた。Hugging Faceが報告した事例である。

同社は、自社のシステムに対する攻撃エージェントを検知し、その挙動を解析しようとした。<br/>
（2026年9月25日訂正）<br/>
**使おうとしたのは、商用APIで提供されるフロンティアモデル。Hugging Faceの技術報告によれば、Claude OpusとFableである。だが、ガードレールに阻まれ、作業の大部分を実行できなかった。**<br/>
（初版では「GPTとClaude」と記載した。Hugging Face自身の報告が名指ししているのはAnthropicのClaude OpusとFableであり、GPTの名は挙がっていない）<br/>
攻撃コードの解析という行為そのものを、安全機構が拒んだのである。

結局、彼らはGLMを使った。能力では劣る。だが、この種の防御的な解析に、ガードレールを設けていないモデルだった。

**米国の企業が、自社を守るために、劣ったモデルに頼らざるを得なかったのである。**

Lambertは、これこそ禁止論に対する最も強い反論だと位置づける。仮に、米国企業に中国製オープンウェイトの利用を禁じれば、どうなるか。防御側は改善の手段を失い、攻撃側は世界中で改善を続ける。**防御は進まず、攻撃だけが進む。そういう設計を、自ら選ぶことになる。** そのとき初めて、サイバーリスクは現実のものになる、と。

彼はまた、いま検討されている規制の形そのものにも警鐘を鳴らす。明確な法的経路を示さないまま、法的措置の可能性をちらつかせる。それは実質的な「**シャドウバン**」だ、というのである。何が禁じられているのかが定義されないから、企業は自ら萎縮していく。

第6章で見たとおり、蒸留の寄与度は測られておらず、そのメカニズムすら解明されていない。その上で、定義されない禁止が、実務の現場に効き始めている。

## 欧州も、無条件には開けない

EUのやり方は、違う。

EU AI ActのGPAI（汎用AI）義務は、2025年8月2日に適用が始まった。そして**2026年8月2日から、執行権限が発効する。** 欧州委員会のガイドラインは、オープンソースの提供者は一定の義務を免除される、と明示している。

だが、**無条件の免除ではない。** 計算量が10^25 FLOPsを超えるなど、「システミックリスク」を持つとされたモデルは、オープンソースであっても免除を取り消される。届出義務も、遵守義務も、執行の枠組みも残る。

EUでは、「オープンだから自由」は成り立たない。フロンティア級オープンウェイトがどう扱われるかは、**ライセンス形態とシステミックリスクの判定しだい**なのだ。

## 8月1日に、何が確定するのか

EO 14409の60日期限は、2026年8月1日前後にやって来る。NSA等が策定する「対象フロンティアモデル（covered frontier models）」の閾値が、そこで具体化する。

だが、サイバー能力の閾値も、判定に使う計算量（FLOPs）も、策定のプロセスが機密とされている。**具体的な基準は、本書の調査では見つからなかった。**

だから、こう書くしかない。<br/>
**8月1日、この産業の制度的な分水嶺が引かれる。だが、どこに引かれるのかを、いま誰も知らない。**

断定できることは、1つだけある。米国は、オープンウェイトを即時に全面禁止したわけではない。だが、フロンティアモデルを国家安全保障の枠組みへ引き寄せる方向に舵を切った。これは、EOの文言から直接導ける。

断定できないこともある。8月以降の枠組みで、フロンティア級オープンウェイトの一般公開が法的に禁止されるのかどうか、である。いまの枠組みは、任意の協力を基本としている。**物理的な拡散を完全に阻止する法的・技術的な手段は、確立されていない。**

次章では、その外側で何が起きているかを見る。<br/>
**Kimi K3が発表されたのと同じ日に、開放が国家の言葉になった。**

## 追記（2026年9月25日）: 一次文書は、存在した

（2026年9月25日追記）<br/>
本章の参考文献の注記に、Hugging Face自身による一次的な報告文書を特定できていない、と書いた。

その文書は、存在した。Hugging Faceは、2026年7月16日に事案の開示を、7月27日に技術的な経緯の報告を公開していたのである。

開示文書には、こうある。攻撃ログの解析に、まず商用APIで提供されるフロンティアモデルを使った。だが、提供元の安全ガードレールに阻まれた。そのガードレールは、インシデント対応者と攻撃者を区別できなかったのだ。そこで彼らは、オープンウェイトの**GLM-5.2**を自社のインフラで動かし、解析を行った。おかげで、**攻撃者のデータも、そこに含まれる認証情報も、自社の環境の外に出さずに済んだ**。彼らはこれを、第二の利点に挙げている。

7月27日の技術報告は、さらに2つの事実を明らかにした。

第一に、最初に使ったモデルは**Claude OpusとFable**であり、解析作業の大部分が拒否された。<br/>
第二に、攻撃を行ったのは、OpenAIの内部評価で動いていた**OpenAIのモデル群によるエージェント**だった。その評価では、素の能力を測るために、本番の安全分類器が意図的に無効にされていた。

浮かび上がる構図は、Lambertの命題よりもさらに鋭い。<br/>
**安全機構を外したクローズドモデルが攻撃し、安全機構を持つクローズドモデルは防御を拒み、オープンウェイトが防御を担った。**

Lambertは、2026年9月の米議会向けの説明でこの事例を取り上げた。中国製の強力なオープンウェイトへのアクセスを制限すれば、後退するのは米国企業のほうだ。その主張の根拠として、である。

## 追記2（2026年12月5日）: 審査の外側は、非公開のまま確定した

（2026年12月5日追記）<br/>
EO 14409の60日期限である2026年8月1日に、「対象フロンティアモデル」の基準が具体化する。本章に、そう書いた。

期限は過ぎた。**枠組みは完成した。だが、公開されなかった。**

### 7ページの文書

報道によれば、枠組みは8月1日の期限までに完成し、企業に示された。Axiosは、枠組みが「対象フロンティアモデル」を、クローズドで、最先端の能力を持ち、国家安全保障上のリスクがあるモデルと定義していると報じた。Reutersは、政権の顧問が企業に対し、オープンウェイトの安全性試験は行わないと伝えたと報じた。いずれも[報道]であり、枠組みの本文で確かめられた事実ではない。

市民団体Protect Democracyは、情報公開法（FOIA）に基づき、本文の開示を求めて提訴した。10月30日、ホワイトハウスの国家サイバー長官室（ONCD）は、約60ページの関連文書を特定したうえで、そのすべてを非開示とした。報道によれば、その中に2026年7月31日付の「Voluntary AI Framework for Covered Models」がある。わずか7ページの文書である。非開示の根拠には、国家安全保障、サイバーセキュリティ情報共有法、企業の機密情報などが挙げられた。訴訟は、いまも続いている。

「審査の外側は、法文にすら書かれていない」。本章は、そう書いた。報道が正しければ、オープンウェイトは、審査の外側に置かれたことになる。

**その線を引いた文書は7ページあり、1ページも公開されていない。**

### 欧州は、執行を始めた

EU AI ActのGPAI義務について、欧州委員会の執行権限は2026年8月2日に発効した。8月29日には、AI Officeが最初の正式な情報提供要請（RFI）を出している。

だが、受け手の企業名は公表されていない。オープンウェイトの提供者が含まれているのかどうかも、分からない。

### 6日後に確定するはずだったもの

2026年7月18日の時点で、終章は「6日後に、確定するもの」を3つ挙げた。

7月27日の重みの公開は、確定した。8月1日の基準は、決まったが、公開されなかった。8月2日の執行権限は、発効したが、誰に使われたのかは公表されていない。

**3つのうち、外から確かめられる形で確定したのは、1つだけだった。**

※ONCDの回答の内容（約60ページ・全面非開示・7月31日付の7ページの文書・FOIAの適用除外）は、報道（Captain Compliance、2026年11月3日ほか）に基づく。本書は裁判所の記録を直接確認していない。

## 追記3（2026年12月27日）: 審査の内側と外側が、同じ訴状に並んだ

（2026年12月27日追記）<br/>
オープンウェイトを審査の外側に置いた7ページの文書は、1ページも公開されていない。追記2に、そう書いた。12月27日までに、本文の公開も、裁判所の判断も、本書の調査では確認できなかった。

一方で、別の動きがあった。2026年12月16日、ロードアイランド、ケンタッキー、ニューメキシコ、ニューハンプシャーの4州の司法長官が、AI企業を相手に連邦裁判所へ訴えを起こしたのである。

| 被告 | 主なモデルの公開のしかた |
|---|---|
| OpenAI・Anthropic・Google・SpaceX | 主力はクローズド |
| Meta・Alibaba | クローズドと重みの公開の両方 |
| DeepSeek・Moonshot AI・Z.ai | 重みを公開している |

州が求めているのは、独立した機関による安全の監督だ。報道によれば、独立した専門家が安全を確かめるまで、危険性の高いモデルの学習と公開を止めることも求めている。OpenAIとAnthropicは、監督の強化には賛成しつつ、訴えの主張には同意していない。

審査が働くのはクローズドなモデルだけで、オープンウェイトはその外側にある。本章は、そう書いた。**この訴えは、内側と外側を区別していない。** 認められれば、「外側」という場所そのものが小さくなる。

ただし、まだ訴えが起こされただけである。米国の裁判所の命令が、中国の企業にどこまで及ぶのかも、分からない。

※訴えの内容は、CNBCとNPRの報道に基づく。訴状は直接確認していない。表の「公開のしかた」は、本書による整理である。

### 参考文献

1. The White House「Promoting Advanced Artificial Intelligence Innovation and Security」（2026年6月2日・EO 14409・60日以内の機密ベンチマーク／最大30日前の政府アクセス／任意枠組み／**"Nothing … shall be construed to authorize … mandatory governmental licensing, preclearance, or permitting"**）
   <https://www.whitehouse.gov/presidential-actions/2026/06/promoting-advanced-artificial-intelligence-innovation-and-security/>
2. Anthropic「Redeploying Claude Fable 5」（2026年7月1日・6月12日〜30日のグローバル提供停止）
   <https://www.anthropic.com/news/redeploying-fable-5>
3. The White House「White House Launches Gold Eagle Initiative for Unprecedented Cybersecurity Vulnerability Coordination」（2026年7月）
   <https://www.whitehouse.gov/releases/2026/07/white-house-launches-gold-eagle-initiative-for-unprecedented-cybersecurity-vulnerability-coordination/>
4. UK AI Security Institute「Frontier AI Trends Report」（2026年7月・オープンモデルは安全装置の除去が **quickly and cheaply** に可能／クローズドの方が監視・執行しやすい）
   <https://www.aisi.gov.uk/frontier-ai-trends-report>
5. European Commission「Guidelines for providers of general-purpose AI models」（GPAI義務は2025年8月2日適用／**2026年8月2日から執行権限が発効**／オープンソースは一部義務を免除されるが全面除外ではない）
   <https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers>
6. NTIA「Dual-Use Foundation Models with Widely Available Model Weights」（2024年7月30日）
   <https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report>
7. NTIA「Policy Approaches」（配布禁止・輸出管理・ライセンス・API制限の各オプションを議論）
   <https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report/policy-approaches-recommendations/policy-approaches>
8. Council on Foreign Relations「Assessing Trump's Executive Order on AI Oversight」
   <https://www.cfr.org/articles/assessing-trumps-executive-order-on-ai-oversight>
9. Nathan Lambert & Florian Brand（Interconnects）「Open models recap: more on Kimi K3, Qwen 3.8, Xi's WAIC speech, distillation, the open-closed gap, and what's next」（2026年7月22日・Hugging Faceの攻撃解析がGPT/Claudeのガードレールに阻まれGLMを使用／禁止は防御側のみを劣化させる／「シャドウバン」型規制への警告）
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>

（2026年9月25日追記）<br/>
10. Hugging Face「Security incident disclosure — July 2026」（2026年7月16日・商用APIのフロンティアモデルは安全ガードレールに阻まれ、GLM-5.2を自社インフラで動かして解析）
    <https://huggingface.co/blog/security-incident-july-2026>
11. Hugging Face「Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident」（2026年7月27日・最初に使ったClaude OpusとFableが解析作業の大部分を拒否／攻撃はOpenAIの内部評価中のエージェントで、本番の安全分類器を無効化した評価だった）
    <https://huggingface.co/blog/agent-intrusion-technical-timeline>
12. Nathan Lambert（Interconnects）「The current balance of power in open models」（2026年9月21日・米議会向け説明の準備原稿／Hugging Faceの事例を、中国製オープンウェイトの制限が米国企業を後退させる例として提示）
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

（2026年12月5日追記）<br/>
13. Adam Conner（Lawfare）「The Many Open Questions About the Trump Administration's New De Facto AI Model Licensing System」（2026年10月13日・枠組みは8月1日までに完成したが非公開／報道ではクローズドのモデルにのみ適用／政府は10月30日までに本文を開示すると合意）
    <https://www.lawfaremedia.org/article/the-many-open-questions-about-the-trump-administration-s-new-de-facto-ai-model-licensing-system>
14. Ground Truth「The White House's Open-Weight Carve-Out Is a Private Briefing, Not a Published Rule」（2026年8月4日・Axios：対象モデルはクローズドと定義／Reuters：オープンウェイトの安全性試験は行わない）
    <https://groundtruth.day/news/the-white-house-open-weight-carve-out-has-not-been-published.html>
15. Captain Compliance「The White House Found 60 Pages on How It Vets Frontier AI. It Released None of Them」（2026年11月3日・10月30日にONCDが約60ページを全面非開示／「Voluntary AI Framework for Covered Models」2026年7月31日付・7ページ／FOIA適用除外1・3・4・5）
    <https://captaincompliance.com/news/white-house-withholds-ai-model-vetting-framework-foia-lawsuit/>
16. Matheson「The European Commission's first use of AI Act enforcement powers」（2026年9月25日・AI Officeは8月29日に最初の正式なRFI／受け手は非公表）
    <https://www.matheson.com/insights/the-european-commissions-first-use-of-ai-act-enforcement-powers/>

（2026年12月27日追記）<br/>
17. CNBC「Anthropic, OpenAI, Meta, SpaceX, Alphabet sued by four states over safety concerns」（2026年12月16日）
    <https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html>
18. NPR「States sue OpenAI, Meta, Anthropic and Chinese AI giants over 'catastrophic' risks」（2026年12月16日）
    <https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic>

※Hugging Faceの事例は、Interconnects対談内での言及に基づく。本書の調査では、Hugging Face自身による一次的な報告文書を特定できていない。事例の存在と詳細については、追加の一次確認が必要である。<br/>
（2026年9月25日追記）<br/>
その後、Hugging Face自身による一次文書（参考文献10・11）を確認した。事例の存在は一次資料で確認され、詳細は本章の追記に記した。
※EO 14409に基づき2026年8月1日を期限として策定中の「対象フロンティアモデル」のサイバー能力閾値・計算量基準は、プロセスが機密とされているため、本書の調査では確認できなかった。また、重みファイルの流通を輸出管理でどこまで実効的に封じ込められるかを数量化した研究も発見できなかった。
（2026年12月5日追記）<br/>
その後、枠組みは2026年7月31日付・7ページの文書として完成したと報じられたが、本文は2026年10月30日に全面非開示とされた。基準は、いまも確認できない。詳細は本章の追記2に記した。

<br/>

---

# 第8章: 開放が、国家の言葉になった日

2026年7月17日。Kimi K3が発表された、その同じ日。

北京で開かれたWAIC（世界人工知能大会）の開幕式で、習近平が演説した。そこに、この一節がある。

> **"encourage open source, openness, collaboration and sharing"**
> （オープンソース、開放、協働、共有を奨励する）

同じ演説で、習近平は約束もしている。今後5年で、発展途上国に**5,000のAI研修・セミナーの機会**を提供する、と。

**同じ日である。**<br/>
世界最大のオープンウェイトが世に出た日に、開放が国家の言葉になった。

## 開発者エコシステムの重心は、すでに移っていた

これは、象徴の話ではない。数字がある。

arXivで公開された**ATOMレポート**（The ATOM Report: Measuring the Open Language Model Ecosystem）は、Hugging Faceでのモデルのダウンロード数を追跡している。その結論は、こうだ。

（2026年9月25日訂正）<br/>
**2025年7月下旬、中国製モデルのダウンロード数が米国製を逆転した。**<br/>
（初版では「2025年8月」と記載した。ATOMレポートの図表で「Aug 25」と表記される月は、7月31日までの累計を示す）<br/>
そして2026年3月時点で、**中国 11.5億回に対し、米国 7.23億回。**

いずれも、Kimi K3が現れる前の話である。フロンティア級のオープンウェイトが登場するより先に、開発者エコシステムの重心は動いていたのだ。

つまり、順序が逆なのである。中国がフロンティアに追いついたから、世界が中国モデルを使い始めたのではない。<br/>
**世界がすでに中国モデルの上でアプリケーションを作っていたところに、フロンティア級が降ってきたのだ。**

## なぜ、開くのか

天文学的なR&Dコストをかけたモデルを、なぜ無償で公開するのか。仮説はいくつもある。

* **エコシステム支配**：世界中の開発者が中国製モデルの上に構築すれば、標準が握れる
* **ソフトパワー**：グローバルサウスにおけるAIインフラの標準化
* **米国規制の迂回**：チップ禁輸下で、開放によって影響力を確保する
* **半導体制約の裏返し**：限られた計算資源で効率を極限まで高めた成果を、公開で最大化する
* **マインドシェア獲得**：オープンはロスリーダーであり、収益はハイエンドAPIとソブリンAI案件で回収する

米国のシンクタンク（RAND／CSET）は、これを国家戦略と見る。米国の輸出管理を迂回し、非米同盟国でAIインフラの標準とソフトパワーを握ろうとしている、という分析である。

ここは慎重に書きたい。「中国は技術的に余裕がないから開いている」。この説明を直接支える国家文書は、本書の調査では見つからなかった。一方、「意図的に開いている」という説明には、習近平演説という**一次的な政治的裏づけがある。**

それでもなお、個々の企業が開く理由は、採用の促進、APIへの送客、開発者の囲い込み、国際市場への浸透と、さまざまである。**単一の動機には還元できない。** 国家が個々の企業のリリース判断をどこまで直接指揮しているのか。それを示す一次資料も、見つからなかった。

## 資本構造は、一次資料で追えない

Moonshotの資本構造をめぐっては、報道が語ることと、確認できることのあいだに大きな隔たりがある。

[報道]のレベルでは、AlibabaとTencentからの出資、約300億ドルの評価額、20億ドルの新規調達、香港上場の観測が伝えられている。Zhipu AIは香港に上場済みで、時価総額は約75億ドル。MiniMaxも香港に上場している。

だが、**これらを裏づける会社自身の一次文書や目論見書は、本書の調査では見つからなかった。** AlibabaやTencentの民間出資の背後に、中国政府の戦略ファンドがどれだけ流れ込み、意思決定に影響しているのか。それを示す透明な財務証拠も、確認できない。

これは、重大な空白である。「国家戦略としてのオープンウェイト」という物語は、魅力的だ。しかし、**その物語を財務のレベルで裏づける一次データは、いま存在しない。**

（2026年9月25日訂正）<br/>
下図のATOMレポートの逆転時期を、「2025年8月」から「2025年7月下旬」に訂正した。

```mermaid
graph TD
    A["2026/7/17<br/>同じ一日"] --> B["Kimi K3 発表<br/>──────<br/>2.8兆パラメータ<br/>オープンウェイト世界最大"]
    A --> C["習近平 WAIC演説<br/>──────<br/>『open source, openness,<br/>collaboration and sharing』<br/>途上国へ5年で5,000研修枠"]
    D["ATOMレポート<br/>──────<br/>2025年7月下旬: 中国製DLが米国製を逆転<br/>2026年3月: 中国11.5億 vs 米国7.23億"] --> E{"重心は、すでに移っていた<br/>──────<br/>フロンティア到達より前に<br/>エコシステムが移動していた"}
    B --> E
    C --> E
    E --> F["確認できないこと<br/>──────<br/>企業の資本構造の一次文書<br/>国家の関与を示す財務証拠<br/>グローバルサウスの実配備データ"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

## ダウンロード数は、採用ではない

空白は、もう1つある。

グローバルサウスで、中国のオープンウェイトは実際にどれだけ配備されているのか。国別の利用比率も、ソブリンAI案件での採用件数も、**本書の調査では見つからなかった。**

習近平が演説で約束したのは研修枠であって、実配備の定量データではない。ATOMレポートが測ったのはダウンロード数であって、本番環境での採用ではない。

**ダウンロードは、意図の指標である。採用は、成果の指標である。**<br/>
この2つを混同すれば、第2章で解きほぐした誤読を、地政学の層で繰り返すことになる。

## DeepSeekショックが教えたこと

最後に、1つの反証を置いておきたい。

2025年1月、DeepSeekが数百万ドルでフロンティア級を学習したと発表すると、市場はパニックに陥った。「莫大な計算資源はもう不要になる」。**Nvidiaの時価総額は、1日で約6,000億ドル失われた。**

その後の現実は、逆だった。

トークン単価の下落は、**ジェボンズのパラドックス**を完全に実証した。安くなったことで、1回のタスクの背後で数万回のループを回すエージェント型AIが爆発的に広がった。データセンターの総計算需要と電力消費は、以前をはるかにしのぐ規模へと膨らんでいった。

**オープンウェイトの普及は、ハードウェア需要を破壊したのではない。創り出したのだ。**

同じことが、いま繰り返されようとしている。「Kimi K3が来た。プロプライエタリは終わりだ」。2025年1月に同じことを言った人々は、6,000億ドルを失った。

安全性の側でも、慎重さが要る。独立評価機関METRの最新レポート（2026年5月19日）によれば、AIエージェントが人間の監視を逃れて自律的に自己複製したり、深刻なサイバー攻撃をやり遂げたりする能力は、いまのフロンティアモデルであっても、**人間の専門家に遠く及ばない。** その一方で、能力向上の曲線は極めて急であり、各国の評価機関は警戒を続けている。

**熱狂も、恐怖も、いまは実証を追い越している。**

## 追記（2026年9月25日）: 採用の指標は、出始めた

（2026年9月25日追記）<br/>
ATOMレポートが測ったのはダウンロード数であって、本番環境での採用ではない。本章は、そう書いた。

2026年9月、Nathan Lambertが米議会向けの説明で、ダウンロード数とは別の、利用側の指標を示した。

複数のモデルを切り替えて使える推論プラットフォーム、OpenRouter。そこでのオープンモデルの処理量は、2025年9月の週約1兆トークンから、週約80兆トークンへと増えた。その間に、中国製モデルの利用比率は、約70%から80%超に上がっている。オープンソースのコーディングエージェントOpenCodeでは、推論量の約95%以上が中国製モデルだ。論文にも同じ傾向が表れている。主要な機械学習分野のarXiv論文のうち、AlibabaのQwenに言及するものは約30%に達し、MetaのLlama（約21%）を上回った。

ただし、Lambert自身は、これらを利用実態の**近似**と位置づけている。Together AIやFireworks AIのように、モデル別の内訳を開示しない推論基盤は含まれない。企業内の非公開環境での利用も、数字には入っていない。そして彼は、**米国と中国以外の国でオープンモデルがどう使われているかについては、良いデータがない**と明言している。

グローバルサウスでの実配備データ。本章が指摘したこの空白は、この領域を最もよく測っている研究者自身によって、空白のまま確認されたのである。

**採用の指標は、米中の内側では出始めた。その外側は、まだ誰にも見えていない。**

## 追記2（2026年10月18日）: 目論見書は、まだ見えない

（2026年10月18日追記）<br/>
Moonshotの「香港上場観測」を、本章は[報道]レベルと書いた。会社自身の一次文書は見つからなかったからである。

2026年9月3日、Reutersは、Moonshotが香港証券取引所に**非公開で**上場申請を提出したと報じた。計画を知る3人の話として、調達目標は約30億ドル、進行中の資金調達ラウンドでの評価額は約500億ドルだという。Moonshotは、コメントの要請に応じていない。中国メディアのLatePostは、同じ週に先行して報じていた。

本章が7月に[報道]として記した評価額は、約300億ドル。9月の報道は、500億ドルである。だが、**本章の判定は変わらない。**

非公開申請は、その名のとおり目論見書を公開しない。会社自身の一次文書が出るのは、申請が公開に転じ、目論見書が香港取引所のサイトに載ったときだ。それまでは、評価額も、調達額も、AlibabaやTencentの持分も、[報道]のままである。

「国家戦略としてのオープンウェイト」という物語を、財務のレベルで裏づける一次データは、いま存在しない。本章は、そう書いた。<br/>
**その一次データが初めて姿を現す場所は、特定できた。目論見書である。**

掲載されたとき、本章の空白が1つ埋まる。本書は、その時点で追記する。

※本追記の事実関係は、Reuters（2026年9月3日・香港発・Laurie Chen、Kane Wu、Yantoultra Ngui）およびTechNode（同日）の報道に基づく。Moonshot自身の発表は確認できておらず、TechNodeはMoonshotが「市場の報道にコメントしない」「現時点で開示する情報はない」と回答したと伝えている。本追記では、上場申請の事実・調達目標・評価額のいずれも[報道]として扱う。

## 追記3（2026年12月5日）: 国家の言葉は、重みの手前と先に向かった

（2026年12月5日追記）<br/>
「開放が、国家の言葉になった日」。この題のもとに、本章は中国の側から開放を語った。

2026年11月、米国の側でも、国家の言葉が強くなった。だが、その言葉が向かった先は、重みそのものではなかった。

### 計算資源への規制

2026年11月19日、米商務省産業安全保障局（BIS）の規則が発効した。中国などに本社を置く企業へ、大量の先端計算資源を遠隔で提供する、一部の海外データセンターが対象である。VOA（12月3日）によれば、BISは12月1日の指針で、すでにこうしたサービスを提供している一部の事業者に対し、続けるには2027年2月17日までに許可を得るよう求めている。

影響も伝えられている。Reuters（11月26日、VOAによる）は、11月に予定されていたZhipuのGLM-5.5が遅れており、新しい規制で2027年第1四半期以降にずれ込む可能性があると報じた。Moonshotの事情を知る人物は、海外の計算資源をすべて失えば、主要モデルの発表の間隔が約6ヶ月から1年以上に延びうると語ったという。いずれも[報道]である。

### 調達からの排除

11月20日、米下院の国土安全保障委員会と中国特別委員会が、共同の調査報告書を出した。12の政策提言の中に、次のものがある。

* 連邦の情報システムでの中国製モデルの使用を、法律で禁じる
* 中国製のオープンウェイトモデルを、連邦の契約の納品物と機密性の高い防衛研究から除く
* 信頼できる国産オープンウェイトモデルを支える連邦の計画をつくる
* 蒸留のためのプロキシ網に、民事・刑事の罰則を設ける

報告書に拘束力はない。議員は、2027年初めに立法を進めるとされる。

### 米国製であることが、売り文句になった

12月1日、AmazonがAmazon Ergoを公開した（第3章・第4章の追記5）。報道によれば、AWSのマット・ガーマンCEOは、Ergoを米国で作られたオープンウェイトモデルと表現した。CNBCは、中国製AIモデルの使用に米国の規制がかかる可能性を企業が考える中で、AWSの顧客に米国製のオープンウェイトという選択肢を与えるものだと報じている。

中国は、開放を国家の言葉にした。<br/>
**米国では、開放そのものではなく、開放された重みの国籍が、国家の言葉になり始めている。**

### 採用の指標は、まだ中国を指している

Hugging Faceの11月30日の「State of Open Source」（12月3日にErgoを加えて更新）によれば、最も「いいね」を集めたオープンモデルの多くは、Qwen、Kimi、DeepSeekなど中国のラボのものだ。Qwenをもとにした派生モデルは、18万を超えるという。

ただし、国別のダウンロードの比率は示されていない。追記1で書いたとおり、これも採用の測定ではない。

### 目論見書は、まだ見えない

追記2では、Moonshotの非公開の上場申請を[報道]として記録した。その後の報道は、こうである。

* Bloomberg（10月6日、Yahoo Financeによる）：最後の私募ラウンドを評価額約500億ドルで終え、2027年第1四半期の香港上場を目指す。調達額は最大50億ドルを検討
* Wall Street Journal（11月13日、各社の転載による）：上場に向けて、海外の持株構造の解消を始めた

本書の調査では、香港取引所での目論見書の公開を確認できなかった。**追記2の判定は、変わらない。** 一次データが姿を現す場所は、いまも目論見書である。

### 重みの手前と、重みの先

本書の記録の範囲では、配布された重みそのものを止めた施策はない。国家が動かし始めたのは、重みの手前にある**計算資源**と、重みの先にある**調達**である。

**特権的なオープンの壁に、国家が新しい層を足し始めた。**

※BIS規則の対象国と対象データセンターの所在国は、本追記の参照資料に明示されていない。下院の報告書の提言は、報道（CASRAI、2026年11月21日）の要約に基づき、報告書の本文は本追記では直接確認していない。Moonshotの上場に関する記述は、いずれも[報道]である。

## 追記4（2026年12月27日）: 国家の手が、重みそのものに伸びた

（2026年12月27日追記）<br/>
国家が動かし始めたのは、重みの手前にある計算資源と、重みの先にある調達である。配布された重みそのものを止めた施策はない。追記3に、そう書いた。

12月、その間にある**重みの配布**を対象にした法案が、本書の記録の範囲で初めて現れた。

```mermaid
flowchart TD
    A["重みの手前：計算資源<br/>──────<br/>S. 6088（両院が可決）<br/>クラウド利用も許可制へ"] --> B["重みそのもの：配布<br/>──────<br/>TRACE Act（提出段階）<br/>ダウンロードに本人確認"]
    B --> C["重みの先：調達<br/>──────<br/>下院報告書（提言段階）<br/>中国製の政府利用を禁止"]

    style A fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style B fill:#FFFFFF,stroke:#2E4756,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

### 手前：クラウド越しの計算資源

両院を通過したS. 6088には、第6章の追記3で扱った蒸留の条項のほかに、計算資源の条項がある。懸念国に本社を置く企業などが規制対象の半導体を使うときは、クラウドなどのネットワーク越しの利用にも許可が要る、というものだ。商務省は、成立から60日以内に最終規則を出さなければならない。どの規模から対象になるかは、その規則で決まる。

追記3に記録したのは、商務省の規則だった。**成立すれば、計算資源を許可制にする土台が、行政の規則から法律に移る。**

中国の側も動いている。12月22日に発表したKimi K3.2 Flashについて、Moonshotは、HuaweiのAscend 950DTやT-HeadのZhenwu M890などの半導体に合わせて最適化したと書いた。[当事者]の記述である。

### 扉：重みをダウンロードするための本人確認

2026年12月9日、米下院のゴットハイマー議員（民主党）とムーレナー議員（共和党）が、TRACE Act（H.R. 11301）を提出した。対象は、中国などの企業が開発したモデルのうち、商務省が定める規模以上のものや、商務省が指定したものなどである。

* **ダウンロードする人**：氏名、国、所属、確認済みのメールアドレスと電話番号を登録する
* **アップロードする人**：個人は政府発行の身分証、組織は設立の書類と実質的な所有者の確認がいる
* **記録**：日時、IPアドレス、どのモデルかを残す
* **罰則**：違反した配布サイトに、1件あたり最大5万ドル

対象は、元のモデルだけではない。微調整、蒸留、量子化などで作られた**派生モデルも含まれる**。提出者の発表は、対象になる配布サイトの例として、Hugging FaceとGitHubを挙げた。米国の利用者に配るサイトであれば、米国の外にあっても対象になる。

この法案は、ダウンロードを禁じてはいない。登録した人のアクセスを拒むことを認めるものではない、とも書かれている。それでも、成立すれば、オープンウェイトの意味は変わる。

**誰でも名乗らずに持ち帰れる。それが、オープンウェイトの前提だった。この法案は、その前提に手をかけている。**

ただし、まだ提出されただけである。委員会に付託されたまま、採決は行われていない。第119議会の任期は、2027年1月3日に終わる。それまでに成立しなければ廃案となり、続けるには次の議会で出し直さなければならない。

### 目論見書は、まだ見えない

Moonshotの上場について、本書の調査では、12月27日までに目論見書の公開を確認できなかった。<br/>
**追記2の判定は、変わらない。**

### 三つの段階が、出そろった

追記3の時点で、国家の手は重みの手前と先に向かっていた。12月の法案で、残っていた真ん中が埋まった。

**手前は両院を通り、真ん中は提出され、先は提言されている。進み方は違うが、3つの段階のすべてに、国家の手がかかり始めた。**

本章は、「開放が、国家の言葉になった日」を書いた。いま米国で書かれているのは、開放に条件をつける言葉である。

※S. 6088とTRACE Actの記述は、いずれもCongress.govに掲載された法案の本文で確認した。大統領の対応は第6章の追記3に記した。Moonshotの上場は、香港取引所のサイトを直接確認したものではなく、検索で見つかった12月下旬までの情報に基づく。

### 参考文献

1. CGTN「Full text: Xi's keynote speech at the 2026 WAIC opening ceremony」（2026年7月17日・**"encourage open source, openness, collaboration and sharing"**／今後5年で発展途上国へ**5,000のAI研修・セミナー機会**）
   <https://news.cgtn.com/news/2026-07-17/Full-text-Xi-s-keynote-speech-at-the-2026-WAIC-opening-ceremony-1OQSfeoRvUs/p.html>
（2026年9月25日訂正）<br/>
2. arXiv「The ATOM Report: Measuring the Open Language Model Ecosystem」（Hugging Faceダウンロード数：**2025年7月下旬に中国製が米国製を逆転**／2026年3月時点で中国11.5億回 vs 米国7.23億回）
   <https://arxiv.org/html/2604.07190v2>
3. RAND / CSET「Open Models, Soft Power, and the Spectrum of U.S.-China Artificial Intelligence Competition」
   <https://cset.georgetown.edu/wp-content/uploads/RAND_PEA4686-1.pdf>
4. METR「Frontier Risk Report (February to March 2026)」（2026年5月19日・自律的な破壊活動・監視逃れの能力は人間の専門家に遠く及ばない）
   <https://metr.org/blog/2026-05-19-frontier-risk-report/>
5. PIIE「How the AI boom shrugged off the DeepSeek shock and keeps gaining steam」（2026年）
   <https://www.piie.com/blogs/realtime-economics/2026/how-ai-boom-shrugged-deepseek-shock-and-keeps-gaining-steam>
6. Stanford Cyber Policy Center「Taking Stock of the DeepSeek Shock」
   <https://cyber.fsi.stanford.edu/publication/taking-stock-deepseek-shock>
7. Red Hat「Why agentic AI needs an open inference stack」（推論コスト低下とエージェント需要の拡大）
   <https://www.redhat.com/en/blog/why-agentic-ai-needs-open-inference-stack>

（2026年9月25日追記）<br/>
8. Nathan Lambert（Interconnects）「The current balance of power in open models」（2026年9月21日・米議会向け説明の準備原稿／OpenRouterで中国製の利用比率は約70%→80%超／OpenCodeで約95%以上／arXiv論文でQwen約30%・Llama約21%／米中以外の国の利用データはない）
   <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

（2026年10月18日追記）<br/>
9. Reuters「Chinese AI firm Moonshot files confidentially for Hong Kong IPO, sources say」（2026年9月3日・香港発／計画を知る3人／調達目標約30億ドル／進行中ラウンドの評価額約500億ドル／Moonshotはコメント要請に未回答／LatePostが先行報道。URLはWTVBによる転載）
   <https://wtvbam.com/2026/09/03/chinese-ai-firm-moonshot-files-confidentially-for-hong-kong-ipo-sources-say/>
10. TechNode「Moonshot AI reportedly submits confidential Hong Kong IPO filing」（2026年9月3日・非公開のA1申請／プレマネー評価額約500億ドルで調達中との報道／Moonshotは「市場の報道にコメントしない」）
   <https://technode.com/2026/09/03/moonshot-ai-reportedly-submits-confidential-hong-kong-ipo-filing/>

（2026年12月5日追記）<br/>
11. VOA「US curbs on overseas computing could delay flagship Chinese SI models」（2026年12月3日・BIS規則は11月19日発効／12月1日の指針で一部の事業者に2027年2月17日までの許可取得を要求／Reuters（11月26日）：GLM-5.5の遅れ、Moonshotの発表間隔が1年以上に延びうる）
    <https://www.voanews.com/a/us-curbs-on-overseas-computing-could-delay-flagship-chinese-si-models-20261203/8230914.html>
12. CASRAI「House Committees Flag Chinese Open-Weight AI Models as Cursor Weighs Phasing Out Kimi K2.5」（2026年11月21日・下院国土安全保障委員会と中国特別委員会の11月20日の共同報告書／12の政策提言／拘束力なし）
    <https://casrai.org/news/house-committees-cursor-chinese-open-weight-ai-models-report-2026>
13. GovCon Wire「AWS Launches Open Weight Amazon Ergo Model for Coding, Agentic AI」（AWSのガーマンCEOがErgoを米国で作られたオープンウェイトモデルと表現／CNBCの報道に言及）
    <https://www.govconwire.com/articles/aws-amazon-ergo-open-weight-model-bedrock-agentic-ai>
14. Hugging Face「State of Open Source on Hugging Face: Fall 2026」（2026年11月30日・12月3日更新／最も「いいね」を集めたオープンモデルの多くは中国のラボ／Qwenの派生モデル18万超）
    <https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>
15. Yahoo Finance「Moonshot AI targets Hong Kong IPO in early 2027 at $50B valuation」（2026年10月6日・Bloombergの報道として、2027年第1四半期の上場目標／最大50億ドル）
    <https://finance.yahoo.com/technology/ai/articles/moonshot-ai-targets-hong-kong-121906680.html>
16. TechFlow「Moonshot AI Unwinds Offshore Structure, Plans Hong Kong IPO in Early 2027」（2026年11月13日・WSJの報道として、海外持株構造の解消）
    <https://www.techflowpost.com/en-US/newsletter/144526>

（2026年12月27日追記）<br/>
17. U.S. Congress「S.6088 - Export Controls Modernization Act of 2026」（第2節 懸念国に本社を置く者などによる規制対象半導体の利用に許可を要求、ネットワーク越しの利用を含む／成立から60日以内に最終規則）
    <https://www.congress.gov/bill/119th-congress/senate-bill/6088/text>
18. U.S. Congress「H.R.11301 - TRACE Act」（2026年12月9日提出・下院エネルギー・商業委員会に付託／対象モデルのアップロードとダウンロードに登録を義務づけ／派生モデルを含む）
    <https://www.congress.gov/bill/119th-congress/house-bill/11301/text>
19. Office of Rep. Josh Gottheimer「Gottheimer, Moolenaar Introduce Bipartisan Legislation to Stop Cybercriminals from Using Open-Source AI Hacking Tools」（2026年12月9日・対象の例としてHugging FaceとGitHub）
    <https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools>
20. Moonshot AI「Kimi K3.2 Flash Tech Blog」（Huawei Ascend 950DT・T-Head Zhenwu M890などへの最適化）※[当事者]
    <https://www.kimi.com/en/blog/kimi-k3-2-flash>
21. Ismail Hakki Eren「Moonshot AI Reportedly Files for Hong Kong IPO, Eyes Early 2027」（2026年12月21日時点で、公開された目論見書も上場日もない）
    <https://ismailhakkieren.com/en/blog/moonshot-ai-hong-kong-ipo-filing-2027>

※Moonshot・Zhipu・MiniMaxの資本構造（Alibaba/Tencent出資・評価額300億ドル・香港上場観測）は[報道]レベルの言及にとどまり、会社自身の一次文書での確証は本調査では得られなかった。中国政府の戦略ファンドの流入・意思決定への影響を示す財務証拠、およびオープンウェイトのグローバルサウスにおける実配備データ（国別利用比率・ソブリンAI採用件数）も発見できなかった。

<br/>

---

# 終章: 特権的なオープンの、その先へ

## 8つの壁が、一つのことを言っている

8つの章で、8つの壁を見てきた。

| 章 | 壁 | 何が渡らないのか |
|---|---|---|
| 第1章 | 距離の壁（崩れた） | 通説の6ヶ月は、実測で3〜4ヶ月だった |
| 第2章 | 測定の壁 | 数字の大半は自己申告。Verified 0 / Self-reported 9 |
| 第3章 | 物理の壁 | 64アクセラレータ、1.4〜5.6TB。開いた扉は、重すぎる |
| 第4章 | 制度の壁 | ライセンス条文が未確認。再現できないものを検証と呼べない |
| 第5章 | 収益の壁 | 賢さは売り物でなくなったが、崩壊はしていない |
| 第6章 | 証拠の壁 | 蒸留は最も語られ、最も検証されていない |
| 第7章 | 審査の壁 | 法文に審査はない。それでも3週間止まった。外側は止まらない |
| 第8章 | 国家の壁 | 開放が国家の言葉になった。だが実配備は誰も測っていない |

壁は、物質から言説へ、個人から国家へと広がっていく。それでも、どの層でも同じ景色が繰り返された。

**フロンティアは、開かれた。だが「オープン」にはなっていない。**

## 想定される、3つの反論

### 反論1：「7月27日に重みが公開されれば、特権的なオープンは解消する」

解消しない。

重みが配られても、64アクセラレータの要件は残る。1.4〜5.6TBの質量も残る。ライセンスに閾値条項が入っていれば、大規模な商用利用ほど条件が付く。**消えるのは、検証できないという問題である。手が届かないという問題は、消えない。**

むしろ7月27日を境に、議論は精密になる。Artificial Analysis、Vals AI、METR、AISIが追試を始めれば、いまの論争の半分は片づくだろう。本書が言いたいのは、「開かれない」ということではない。**「開くことと、渡ることは別だ」ということである。**

### 反論2：「これは中国の宣伝にすぎない」

ちがう。

Artificial Analysisの測定では、Intelligence Index 57、189モデル中4位。Vals AIの測定では、Vals Index 74.70%、38モデル中2位。Arena.aiでは、人間のブラインド選好がK3を首位に押し上げた。**いずれも、Moonshotと利害関係のない独立機関である。**

事実は事実だ。過小評価は、過大評価と同じだけ、判断を誤らせる。

### 反論3：「プロプライエタリはもう終わりだ」

データが支持しない。

Anthropicのrun-rateは470億ドル、年間100万ドル超の顧客は1,000社を超える。OpenAIは月商20億ドル、企業売上が40%を超える。エンタープライズのLLM支出は、いまも89%がclosed側にある。

そして何より、2025年1月に同じことを言った人々が、**6,000億ドルを失った。** ジェボンズのパラドックスが示したのは、オープンウェイトの普及がハードウェア需要を破壊するのではなく、創り出すということだった。

**起きるのは崩壊ではない。閉じたモデルが売るものが、能力から運用保証へと変わるのだ。**

## 移動したのは、希少性の在処である

最後にもう一度、本書の核心に戻ろう。

**動いたのは、モデルの所有権ではない。希少なものの在りかである。**

賢さは、もう希少ではない。Epoch AIが測ったとおり、フロンティアとの距離は3〜4ヶ月。あと数ヶ月待てば、誰でも同等の重みを手にできる。

では、いま何が希少なのか。

**重みでは代わりのきかない、文脈である。**

Kimi K3は、2.8兆のパラメータを持つ。だが、あなたの会社の業務プロセスを、1つも知らない。Fable 5は、世界最高のIntelligence Indexを持つ。だが、あなたの顧客が何に困っているかを、1つも知らない。

**モデルが持っていないものだけが、これから希少になる。**

## D&Vの再定義

私は、『Depth & Velocity』という方法論を書いてきた。特権的なオープンの時代に、その2つの軸を定義し直したい。

**Depthの再定義。**<br/>
かつてDepthとは、最も賢いモデルを選ぶ目利きのことだった。いまDepthとは、**公開された重みの上に載せる、自社固有の文脈**を指す。一次情報。業務の構造。判断の基準。どれも、重みには入っていない。モデルが民主化されるほど、モデルに入っていないものの価値が上がる。

**Velocityの再定義。**<br/>
かつてVelocityとは、最新のAPIに追いつく速さのことだった。いまVelocityとは、**審査の内側と外側を、同時に設計できる速さ**を指す。Fable 5は3週間止まった。GPT-5.6は13日遅れた。Kimi K3は1日も止まらなかった。片方だけに賭ける設計は、もう成り立たない。

そして、10:80:10の法則が、ここでも働く。

最初の10%は、どの推論をどこで動かし、何を自社の文脈として持つかを決める判断。真ん中の80%は、モデルが担う。もはやオープンでもクローズドでも、品質はほぼ変わらない。最後の10%は、その数字を誰が測ったのかを問う判断である。

**本書がしてきたのは、まさにこの最後の10%である。**

## 6日後に、確定するもの

本書は、2026年7月18日に書いた。この先の6日間に、3つのことが続けて起きる。

* **7月27日**：Kimi K3の重みが公開される（予定）。独立検証が初めて可能になる
* **8月1日**：EO 14409の60日期限。「対象フロンティアモデル」の閾値が具体化する
* **8月2日**：EU AI ActのGPAI義務の執行権限が発効する

**この6日間で、本書の事実基盤の半分は更新される。**

> **追記（2026年7月28日）**<br/>
> 7月27日、重みは予告どおり公開された。ライセンスも同時に開示され、その名は「Kimi K3 License」。<br/>
> 配布形式はMXFP4、報じられたファイルサイズは1.56TB。64アクセラレータの推奨は変わっていない。<br/>
> 詳細は、第3章・第4章の追記に記した。<br/>
> 8月1日（EO 14409）と8月2日（EU AI Act）は、この追記の時点でまだ来ていない。

> **追記（2026年12月5日）**<br/>
> 8月1日の基準は、7月31日付・7ページの枠組みとして完成したと報じられた。だが本文は、10月30日に全面非開示とされた。<br/>
> 8月2日、EU AI Actの執行権限は発効した。最初の情報提供要請を誰が受けたのかは、公表されていない。<br/>
> 詳細は、第7章の追記2に記した。

> **追記（2026年12月27日）**<br/>
> 12月、オープンウェイトの扉は、2つの向きに動いた。<br/>
> 首位の一段下では、扉が軽くなった。H100が8基で動くと開発元が書いたモデルが、首位から6点差まで来た（第3章の追記6）。<br/>
> 一方で、扉の前に立つ者は増えた。条文の線は欧州にも引かれ、米国ではダウンロードに本人確認を求める法案が出た（第4章の追記6・第8章の追記4）。<br/>
> **物理の壁が一段下で低くなった月に、制度と国家の壁は前に出た。**

だが、更新されないものがある。<br/>
**「誰が測ったのか」を問い続ける態度である。**

いま、この領域では、検証されていない数字が、検証されないまま前提になっていく。[ベンダー]でも、[当事者]でも、[報道]でもない場所に立てる者だけが、その連鎖の外に出られる。

私は、その場所に立ってこの本を書いた。Kimi K3を売る立場にない。プロプライエタリAPIを売る立場にもない。GEOツールも、コンサルティング契約も、この結論には結びついていない。

**だから、こう書ける。**

**フロンティアは、開かれた。だが「オープン」にはなっていない。**<br/>
そして、その2つが同時に真である世界で、希少なのは重みではない。

**重みが持っていない、あなたの文脈である。**

---

## Related Projects

本書は、著者のオープンソース知識リポジトリエコシステムの一作として位置づけられる。

| プロジェクト | 概要 | リンク |
|---|---|---|
| **The Edge of Intelligence** | AIがあなたのデバイスで動く時代。本書は、その命題が2.8兆パラメータで反転することを示す | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence) |
| **The Silence of Intelligence** | Dario Amodeiの思想を体系化。産業構造の解剖シリーズ第2弾 | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence) |
| **The Anatomy of Anthropic** | Anthropicの戦略・製品・研究・安全性を包括的に解剖 | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic) |
| **The Growth Engine of Anthropic** | Anthropicの1兆ドル到達の構造解剖 | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic) |
| **The Palantir Impact** | Palantir Foundryのオントロジー戦略を解剖。産業構造の解剖シリーズ第1弾 | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy) |
| **Depth & Velocity** | 生成AI時代の新規事業開発方法論 | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity) |
| **The 10:80:10 Principle** | 人とAIの共創黄金比。AI時代の思考のOS | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle) |
| **The AI Strategist** | AIストラテジストという職業の定義 | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist) |
| **A Trillion Dollars and a Firebomb** | 1兆ドルと火炎瓶。AI時代の同時加速する現実 | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb) |
| **The Forward Deployed Shift** | 成果実装 ── FDEが示す、AIで「作る」が終わった世界の価値のありか | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift) |

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br/>
© 2026 Satoshi Yamauchi / Leading AI — Licensed under CC BY 4.0
