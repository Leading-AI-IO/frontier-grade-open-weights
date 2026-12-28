# Frontier-Grade Open Weights — Have Frontier-Class Open-Weight Models Truly Opened Up?

> **"They matched the frontier. But no one can hold them."**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/frontier-grade-open-weights)

![cover](../../assets/ogp_design.png)

<br/>

---

# Prologue: The Day Everyone Said It Had Opened

July 17, 2026, Beijing.<br/>
Chinese AI company Moonshot AI announced a new 2.8-trillion-parameter model, Kimi K3.<br/>
It was the largest open-weight model in the world—at least among models whose trained parameters were to be released.<br/>
Reuters reported that its performance was “approaching Anthropic’s state-of-the-art model, Fable.”

The market delivered its verdict that same day.<br/>
A single sentence—that open weights had reached the frontier—shook assumptions worth hundreds of billions of dollars.<br/>
But that day, there was another fact.

**The weights had not been released.**

At the time, independent evaluator Artificial Analysis labeled Kimi K3 **“weights not publicly available.”**<br/>
Another independent evaluator, Vals AI, went further, listing the license type as **“Proprietary — contact us to get access.”**<br/>
Moonshot’s own official blog promised only that the full weights would be released on **July 27, 2026**.

The world’s largest open-weight model was not yet open on the day it was announced.<br/>
This book begins in that ten-day gap.

## The World’s Largest Open-Weight Model Reached the Frontier

First, let us establish what actually happened.

According to measurements by the independent organization Artificial Analysis, Kimi K3 scored **57** on the Intelligence Index, ranking **4th out of 189 models**.<br/>
The only models above it were Claude Fable 5 at 60 and GPT-5.6 Sol at 59.<br/>
K3 landed at **roughly the same level** as GPT-5.5 and Claude Opus 4.8.<br/>
On the Vals Index, produced by another independent evaluator, it scored **74.70% (±0.96)**, ranking **2nd out of 38 models**.<br/>
And in Arena.ai’s Frontend Code Arena—a human blind-preference evaluation—**K3 surpassed Claude Fable 5 and took first place**.

(Added on September 25, 2026)<br/>
The figures “57” and “4th” above are the values shown on Artificial Analysis’s model page as of July 18, 2026.<br/>
Artificial Analysis has since revised its Intelligence Index and recalculates previously published values under each new version, so the same page now shows Kimi K3 (max) at **44** (details in the addendum to Chapter 2).<br/>
In addition, the article Artificial Analysis published on July 17 describes Kimi K3’s rank as “#3.” The discrepancy with the “4th” shown on the page this book consulted cannot be resolved, because the page as displayed at that time can no longer be checked.

One point requires precision.<br/>
Of the claims that K3 was “approaching Fable 5” or “substantially outperforming Opus 4.8 and GPT-5.6 Sol,”<br/>
**independent organizations measured only the aggregate indices and arena rankings**.<br/>
Moonshot’s own technical blog claimed that K3 outperformed Opus 4.8 and GPT-5.6 Sol on its internal coding benchmarks, including GPU-kernel optimization,<br/>
while also assessing that **its overall performance remained below Claude Fable 5**.<br/>
In other words, some of the areas in which the model was reported to have “surpassed” the frontier include areas where the company itself wrote that it had not.

The boundary between self-reporting and independent measurement appears in an even more explicit form.<br/>
On the DeepSWE Leaderboard, K3 is listed in third place with a score of 67.5%.<br/>
But the same page states: **Verified 0 / Self-reported 9**.<br/>
Zero verified entries. All nine listed entries are self-reported.

Why insist on this distinction?<br/>
Because in shocks of this kind, numbers take on lives of their own.<br/>
The story that “a Chinese open model beat Claude” is simple and highly shareable.<br/>
But the independent measurements show “fourth overall” and “first in a specific domain.”<br/>
This book was written not to ride the wave of excitement, but to understand the **structure** of that excitement.<br/>
That is why precision matters from the very first number.

And once we insist on precision, a more important fact emerges.<br/>
**The conventional wisdom that “open weights lag by six months” was already dead.**<br/>
According to the independent research organization Epoch AI, the capability gap between open and closed models averaged **3.5 months**—a seven-point ECI gap—from January 2023 through October 2025,<br/>
and averaged **four months**—an eight-point ECI gap—from January 2026 through May 28.<br/>
Kimi K3 was not a mutation. It was merely the endpoint of a distance that had been narrowing for three years.

But matching performance and having that performance placed in your hands are two different things.<br/>
What happened on July 17, 2026 can be summarized in a single diagram.

```mermaid
graph LR
    A["2026/7/17<br/>Kimi K3 announced<br/>2.8T parameters<br/>World's largest open-weight model"] --> B["Independent measurements<br/>──────<br/>AA Index 57 / 4th of 189<br/>Vals Index 74.70% / 2nd of 38<br/>1st in Frontend Code Arena"]
    A --> C["Self-reported<br/>──────<br/>DeepSWE 67.5% / 3rd<br/>Verified 0 / Self-reported 9"]
    A --> D["Status of the weights<br/>──────<br/>weights not publicly available<br/>Scheduled release: 2026/7/27"]
    D --> E["Execution requirements<br/>──────<br/>64+ accelerators recommended<br/>Approx. 5.6 TB in BF16"]
    B --> F{"Privileged Open<br/>──────<br/>It matched the frontier.<br/>But it was not handed over."}
    C --> F
    E --> F
    F --> G["Practical access<br/>──────<br/>Hosted API<br/>$3 / M input · $15 / M output"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style D fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

The areas reached by independent measurement are brightly lit, while self-reporting and physical constraints remain dark.<br/>
And every path converges on a single point.<br/>
On the day it was announced, the only practical gateway to the world’s largest open-weight model was Moonshot’s API.

## What This Book Means by “Privileged Open”

So: can you actually run the model that matched the frontier?

Moonshot writes in its official blog that inference efficiency benefits from a large high-bandwidth communication domain, and therefore **recommends deployment on a supernode with at least 64 accelerators**.<br/>
The weights of a 2.8-trillion-parameter model require approximately 5.6 TB in BF16, 2.8 TB in INT8, and even 1.4 TB in INT4, based on simple arithmetic from the total parameter count.<br/>
**Being able to download a model and being able to run it are different things.**<br/>
For most users, the only realistic option is a hosted API—in other words, paying Moonshot.<br/>
$3 per million input tokens and $15 per million output tokens. An open-weight model is being sold as a paid API.

This book captures that condition in a single phrase: **Privileged Open**.

Privileged Open describes a state in which **a model is indeed open in the sense that its weights are released,<br/>
yet the ability to possess, run, and modify those weights remains concentrated among a limited set of actors**.<br/>
No one owns it exclusively. But not everyone can use it.<br/>
The release is real; access is an illusion.

Why introduce “Privileged Open” instead of relying on the established term “open weight”?<br/>
Because as long as the debate remains trapped in the binary of “open versus closed,”<br/>
we will **permanently misidentify what actually moved**.<br/>
What moved was not ownership of the model. What moved was the **location of scarcity**.<br/>
Intelligence is no longer scarce. So what is scarce now?<br/>
The entire argument of this book is contained in that one question.

| | “Openness” in the conventional narrative | Privileged Open (this book’s observation) |
|---|---|---|
| Release of weights | Release means anyone can obtain them | Release is scheduled; obtaining and running are separate issues |
| Execution environment | Runs locally | A supernode-class environment with 64 accelerators is recommended |
| Practical usage model | Self-hosting | Paying for a hosted API ($3/$15) |
| Verifiability | Anyone can reproduce it | Independent verification is impossible until the weights are released |
| License | Equivalent to open source | K3’s formal license text remains unconfirmed |
| Outcome | Democratization of intelligence | Reconcentration of intelligence |

*This table reflects observations as of July 18, 2026. The weights were released on July 27, and the license text (Kimi K3 License) was disclosed at the same time. The execution requirements have not changed. See the addenda to Chapters 3 and 4.*

(Added on October 18, 2026)<br/>
The right-hand column of this table is an observation of Kimi K3. Since then, GLM-5.3 (weights released August 27–28, 2026; 753B; GLM-5.3 License) and DeepSeek V4.1 Flash (released September 10, 2026; 552B; MIT License) have published their weights, and the combination of license text and storage size is no longer a single pattern. See Addendum 3 to Chapter 3 and Addendum 3 to Chapter 4.

(Added on December 5, 2026)<br/>
Since then, Kimi K3.1 Pro (released November 4, 2026; 2.8T; 1.56TB; Kimi K3.1-Pro License) and Amazon Ergo (released December 1, 2026; 1.1T; 626GB; Amazon Ergo Open-Weights License) have published their weights. See Addendum 5 to Chapter 3 and Addendum 5 to Chapter 4.

(Added on December 27, 2026)<br/>
Since then, Mistral 5 Flash (released December 17, 2026; 422B; about 258GB; Mistral 5 Ecosystem Open-Weight License) and GLM-5.4 (weights released December 23, 2026; 754B; about 780GB; GLM-5.4 License) have joined them. See Addendum 6 to Chapter 3 and Addendum 6 to Chapter 4.

## Who This Book Is For—and Its Map

This book is written for three groups.

* First, **executives and AI strategy leaders being asked, “A Chinese open model has arrived. Should we change our strategy?”**<br/>
Some parts should change; others should not. The data draws that line clearly.

* Second, **investors, business developers, and engineers staking capital or careers on the future of the AI-lab industry**.<br/>
Neither “proprietary will collapse” nor “nothing will change” is supported by the data.

* Third, **readers who want to understand AI regulation and geopolitics as structures rather than headlines**.<br/>
The American frontier effectively passes through a pre-release review. And every review has an outside.

The map of the book is as follows.<br/>
First, we establish the fact that the distance narrowed and then stabilized (Chapter 1).<br/>
Next, we ask who measured that fact and confront the limits of measurement itself (Chapter 2).<br/>
Then we dissect why release still does not mean transfer, through the **wall of physics** (Chapter 3) and the **wall of institutions** (Chapter 4).<br/>
We then test, using primary revenue data, what AI labs are selling after intelligence itself ceases to be scarce (Chapter 5),<br/>
and show that distillation—the central dispute—is blocked by a **wall of evidence** (Chapter 6).<br/>
Finally, we examine what is happening outside the **wall of review** (Chapter 7),<br/>
and move to the day openness became the language of the state, crossing the **wall of nations** (Chapter 8).

The walls expand from matter to discourse, from individuals to states.<br/>
Yet at every layer, the same proposition repeats itself.<br/>
The frontier opened. But it did not become “open.”<br/>
In a world where both statements are true at once, what is scarce—and who wins?<br/>
We will answer, step by step, from primary data and structure.

### References

1. Reuters, “China AI firm Moonshot unveils new model said to approach ‘Fable’ performance” (July 17, 2026)
2. Moonshot AI, “Kimi K3 Tech Blog: Open Frontier Intelligence” (July 16, 2026)
   <https://www.kimi.com/blog/kimi-k3>
3. Artificial Analysis, “Kimi K3 – Intelligence, Performance & Price Analysis” (weights not publicly available)
   <https://artificialanalysis.ai/models/kimi-k3>
4. Vals AI, “Kimi K3” (Vals Index 74.70% ±0.96 / 2nd of 38 models / License type: Proprietary)
   <https://www.vals.ai/models/kimi_kimi-k3>
5. LLM Stats, “DeepSWE Leaderboard” (K3 67.5%, 3rd / Verified 0 / Self-reported 9)
   <https://llm-stats.com/benchmarks/deepswe>
6. Epoch AI, “Open-weight models lag state-of-the-art by around 3 months on average” (October 30, 2025)
   <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models>
7. Epoch AI, “Open models lag state-of-the-art closed models by 4 months” (May 29, 2026)
   <https://epoch.ai/data-insights/open-closed-eci-gap>

(Added on September 25, 2026)<br/>
8. Artificial Analysis, “Kimi K3 achieves #3 in the Artificial Analysis Intelligence Index, comparable to Opus 4.8 and GPT-5.5” (July 17, 2026; Intelligence Index 57 / rank stated as “#3”)
   <https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5>

<br/>

---

# Chapter 1: Six Months Had Become Three

“Open weights have caught up with the frontier.” In July 2026, that sentence traveled around the world.<br/>
But if they had caught up, how far behind had they been?

Most people answer: six months.<br/>
Open-weight models lag the proprietary frontier by about six months—an industry cliché.<br/>
But who measured those six months?

## No One Knows Where the Conventional Wisdom Came From

In the research for this book, I could not identify a primary source for the figure “six months.”<br/>
It circulates widely, appears in articles, and even serves as an assumption in investment decisions,<br/>
yet it cannot be traced to an independent study using a rigorous methodology.

There are, however, organizations that **do measure the gap**.<br/>
And their number is not six months.

The independent research organization Epoch AI continuously measures the capability gap between open and closed models using its Epoch Capabilities Index (ECI).<br/>
Its published figure as of October 30, 2025 was:<br/>
**From January 2023 through October 2025, the average lag was 3.5 months, with a seven-point ECI gap.**

In its May 29, 2026 update, the figure became:<br/>
**From January 1 through May 28, 2026, the average lag was four months, with an eight-point ECI gap.**<br/>
Under a stricter criterion, six months.

In other words, the conventional “six months” was the upper bound under the most conservative standard.<br/>
The center of the empirical estimate is three to four months.<br/>
**The distance had already narrowed long before Kimi K3 appeared.**

## Measure the Same Phenomenon, Get an Answer Twice as Large

There is another important fact.<br/>
Depending on the evaluator, the answer differs by more than a factor of two.

The UK AI Security Institute (AISI), in its July 2026 Frontier AI Trends Report, summarized the gap as follows:<br/>
**Four months using Artificial Analysis’s Intelligence Index.<br/>
Eight months using METR’s time-horizon tasks.**

Both are independent organizations. Both take measurement seriously.<br/>
Yet **the answer doubles depending on how “capability” is defined**.

Stanford HAI’s AI Index 2025 offers another perspective.<br/>
In Chatbot Arena, the gap between open and closed models narrowed<br/>
from 8.04% in January 2024 to 1.70% in February 2025.<br/>
That is a score gap, not a time gap.

Three independent organizations use three different metrics and produce three different numbers.<br/>
But they agree on the direction: **the gap has narrowed from years to months.**

```mermaid
graph LR
    A["Conventional wisdom<br/>──────<br/>Open models lag by 6 months<br/>Primary source unidentified"] -.->|"Replaced by measurement"| B{"Center of independent estimates<br/>──────<br/>3–4 months"}
    C["Epoch AI / ECI<br/>2023.1–2025.10<br/>Avg. 3.5 months / 7-point gap"] --> B
    D["Epoch AI / ECI<br/>2026.1–2026.5<br/>Avg. 4 months / 8-point gap"] --> B
    E["AISI / AA Index<br/>4 months"] --> B
    F["AISI / METR<br/>8 months"] --> B
    G["Stanford HAI / Arena<br/>8.04% → 1.70%<br/>(score gap, not time gap)"] --> B

    style A fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style B fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## Kimi K3 Is Only One Model in a Line

The gap did not narrow because K3 was uniquely exceptional.<br/>
In the first half of 2026, open-weight models claiming frontier-class performance appeared in succession.

* **DeepSeek V4 Pro**: 1.6 trillion parameters / 49B active / one-million-token context (April 2026)
* **Meituan LongCat 2.0**: 1.6 trillion parameters / average 48B active / one-million-token context (June 30, 2026). Officially announced as having completed the entire training-to-inference pipeline on a domestic computing cluster
* **MiniMax M3**: one-million-token context and native multimodality; self-described as “the first open-weight model with three frontier capabilities”
* **GLM-5.2**: 81.0 on Terminal-Bench 2.1 and 62.1 on SWE-bench Pro

Then Kimi K3 moved to the front of the line with 2.8 trillion parameters.<br/>
Its architecture is Stable LatentMoE—an extremely sparse design in which only 16 of 896 experts are active.<br/>
Out of 2.8 trillion total parameters, only 104B are active: roughly 3.7%.<br/>
The design uses sparsity to combine vast knowledge capacity with efficient inference.

What about open weights from the United States?<br/>
OpenAI’s gpt-oss-120b is released under Apache 2.0, a genuinely permissive license,<br/>
but it has 117B parameters (5.1B active) and an Artificial Analysis Intelligence Index of 24.<br/>
Meta’s Llama 4 Maverick has 402B parameters, 17B active, a one-million-token context window, and an Index of 14.

Place those scores against Kimi K3 at 57, Fable 5 at 60, and GPT-5.6 Sol at 59, and the landscape is unmistakable.<br/>
**The issue is not that “the United States has no open-weight models.”<br/>
It is that American open weights are no longer the protagonists of frontier-class open weights.**

## The Gap Narrowed—and Then Stabilized

We can compress the facts so far into one proposition.

**The distance between open and closed models narrowed over three years, then stabilized at a scale of several months.**

What is surprising is not that Kimi K3 arrived.<br/>
What is surprising is that **the industry debated using the figure “six months” without anyone knowing the actual distance**.<br/>
Conventional wisdom was replaced by measurement. And measurement produced a shorter number.

But we should not stop here.<br/>
Epoch AI, AISI, and Stanford HAI are all independent evaluators.<br/>
So who measured the numbers circulating about Kimi K3 itself?

The next chapter asks that question.

## Addendum (September 25, 2026): The Gap as Described Before Congress

(Added on September 25, 2026)<br/>
In September 2026, Nathan Lambert of Interconnects briefed members and staff of the U.S. Congress on the state of open models and published his prepared remarks.<br/>
By Lambert’s estimate, Chinese open-weight models are **about 2–5 months** behind the closed U.S. frontier, while U.S. open-weight models are **about 6–9 months** behind.<br/>
He also notes that the gap is smallest in tasks with clear user demand, such as agentic coding, and larger in open-ended scientific tasks such as physics or biology.

This is consistent with this chapter’s proposition: **the gap stabilized at a level of a few months.**<br/>
It is, however, a researcher’s estimate, not continuous measurement of the kind Epoch AI performs.<br/>
And the estimate brings another fact into view.<br/>
**The open-weight models closest to the frontier are Chinese; U.S. open-weight models sit several months further away.**

## Addendum 2 (October 19, 2026): U.S. Open Weights Have Rejoined the Line

(Added on October 19, 2026)<br/>
This chapter wrote that "U.S. open-weight models are no longer the protagonists of frontier-grade open weights."<br/>
The evidence was gpt-oss-120b at Index 24 and Llama 4 Maverick at Index 14—both July 2026 values on v4.1.

On October 15, 2026, Meta published the weights of Muse Spark Open on Hugging Face.<br/>
In its official blog, Meta calls it "the most capable US open-weight model to date."<br/>
According to the official model card, it has 816B total parameters, 42B active, a one-million-token context window, and is natively multimodal.

Placed again on the same ruler—Artificial Analysis Intelligence Index v4.3.2:

| | Developer | Intelligence Index (v4.3.2) |
|---|---|---|
| GLM-5.3 (max) | Z.ai (China) | 45 |
| Kimi K3 (max) | Moonshot AI (China) | 44 |
| **Muse Spark Open (Xhigh)** | **Meta (U.S.)** | **39** |
| DeepSeek V4.1 Flash (max) | DeepSeek (China) | 39 |
| gpt-oss-120b (High) | OpenAI (U.S.) | 12 |
| Llama 4 Maverick | Meta (U.S.) | 9 |

The two U.S. models this chapter used as evidence now score 12 and 9 on the current version.<br/>
Muse Spark Open scores 39. The gap to the highest Chinese score (GLM-5.3 at 45) is now **six points**.<br/>
On the same version, the gap between gpt-oss-120b and GLM-5.3 is 33 points.

On October 17, 2026, Lambert wrote that "in many ways, the gap between the best American and Chinese models has been reduced roughly by half."<br/>
That is a researcher's assessment, not a measurement. This addendum treats only the figures in the table above as facts.

This chapter's proposition—**the gap stabilized at a level of a few months**—does not move with this addendum.<br/>
What moved is the other fact that Addendum 1 brought into view.<br/>
**U.S. open weights are still not the protagonists. But they have rejoined the line.**

Matching in performance and reaching people's hands are different matters.<br/>
The execution requirements of Muse Spark Open are recorded in Addendum 4 to Chapter 3, and its conditions of use in Addendum 4 to Chapter 4.

*The figure of 39 for Muse Spark Open also appears in Meta's official model card. This addendum uses the value confirmed on Artificial Analysis's model page (accessed October 19, 2026). The current values for gpt-oss-120b and Llama 4 Maverick were confirmed on the same company's model pages on the same day. The values for GLM-5.3, Kimi K3, and DeepSeek V4.1 Flash are those in Addendum 3 to Chapter 3 (accessed October 18, 2026).

## Addendum 3 (December 5, 2026): When the Ruler Changed, the Gap Changed

(Added on December 5, 2026)<br/>
Addendum 2 put the gap between the best U.S. and Chinese open-weight models at 6 points on Artificial Analysis Intelligence Index v4.3.2.<br/>
On October 27, 2026, Artificial Analysis revised the Intelligence Index to v5 (the details are in Addendum 2 to Chapter 2).<br/>
In its announcement, the company wrote that the gap between the top closed model and the top open-weight model had **"widened from 3 points to 12."**<br/>
According to the same announcement, among models whose weights had been released that day, the highest were DeepSeek V4.1 Flash 1017 (max) and GLM-5.3 (max) at 32, 26 points behind the leader, Claude Opus 5.5 (58).<br/>
Kimi K3.1 Pro, listed as the top open-weight model, had not yet released its weights at that point.

Here is the line-up again, as displayed on December 5, 2026 (v5.0.2).

| | Developer | Weights | Intelligence Index (v5.0.2) |
|---|---|---|---|
| Claude Fable 5.2 (Max) | Anthropic (U.S.) | Not released | 65 |
| **Kimi K3.1 Pro** | **Moonshot AI (China)** | **Released (November 4)** | **47** |
| **Amazon Ergo** | **Amazon (U.S.)** | **Released (December 1)** | **38** |
| Tencent Hy4 | Tencent (China) | Released | 35 |
| DeepSeek V4.1 Flash 1017 (Max) | DeepSeek (China) | Released | 32 |
| GLM-5.3 (max) | Z.ai (China) | Released | 32 |
| Inkling 2 Small | Thinking Machines (U.S.) | Released | 31 |
| Muse Spark Open (Xhigh) | Meta (U.S.) | Released | 25 |
| gpt-oss-120b (High) | OpenAI (U.S.) | Released | 4 |

The gap between the top closed model and the top open-weight model is **18 points**.<br/>
The top U.S. open-weight model is no longer Muse Spark Open but Amazon Ergo, 9 points behind the top Chinese model.<br/>
The "6 points" in Addendum 2 is a v4.3.2 value and cannot be compared with the "9 points" on v5.0.2.

This chapter's proposition—**the gap stabilized at a level of a few months**—is a proposition about a gap measured in months.<br/>
What v5 shows is a gap in points, not in months. This addendum neither confirms nor refutes the proposition.<br/>
One fact remains, however. Before any model changed, a change of ruler alone widened the gap between the leaders from 3 points to 12.<br/>
This chapter wrote, "Measure the same phenomenon, get an answer twice as large." Under v5, the answer was not twice as large but four times.

On October 28, 2026, Lambert wrote of v5 that the previous version "was flattering the open weight models too strongly."<br/>
In the same post, he also wrote that the idea of open models' demise "seems greatly exaggerated."<br/>
Both are a researcher's assessments, not measurements.

**Whether the gap narrowed or widened depends on which ruler you choose.**<br/>
This book adopts neither answer. It adopts only numbers that carry a version and a date.

*The values in this addendum are those displayed on Artificial Analysis's leaderboard and model pages (accessed December 5, 2026). Kimi K3.1 Pro was shown at 46 at the v5 announcement (before its weights were released) and at 47 on the current v5.0.2. The Kimi K3 model page now displays its Intelligence Index as "N/A" on the current version.*

## Addendum 4 (December 27, 2026): The Gap in Points Widened, While the Models Behind the Leader Closed In

(Added on December 27, 2026)<br/>
Addendum 3 put the gap at 18 points as of December 5, 2026.<br/>
In the three weeks since, both the models and the ruler have moved.

On December 18, Artificial Analysis revised the Intelligence Index to v5.1 (the details are in Addendum 3 to Chapter 2).<br/>
In its announcement, the top open-weight model, Kimi K3.1 Pro, scored 43, 19 points behind the overall leader.<br/>
Claude Opus 5.6 has since taken over as the top closed model. Here is the line-up again, as currently displayed (v5.1.1).

| | Developer | Weights | Intelligence Index (v5.1.1) |
|---|---|---|---|
| Claude Opus 5.6 (Max) | Anthropic (U.S.) | Not released | 65 |
| **Kimi K3.1 Pro (Max)** | **Moonshot AI (China)** | **Released (November 4)** | **43** |
| DeepSeek V4.1 Flash 1214 (Max) | DeepSeek (China) | Released (December 14) | 40 |
| **GLM-5.4 (Max)** | **Z.ai (China)** | **Released (December 23)** | **37** |
| **Mistral 5 Flash (Max)** | **Mistral (France)** | **Released (December 17)** | **37** |
| Amazon Ergo | Amazon (U.S.) | Released (December 1) | 35 |
| Tencent Hy4 | Tencent (China) | Released | 32 |
| Inkling 2 Small | Thinking Machines (U.S.) | Released | 28 |

The gap between the top closed model and the top open-weight model is **22 points**.<br/>
Because the index version differs from the 18 points in Addendum 3, this cannot be written as "four points wider in three weeks."

What moved was the group behind the leader.<br/>
Four models whose weights were released in December now line up between 35 and 40, three to eight points behind the open-weight leader.<br/>
The top model from outside China is no longer Amazon Ergo of the United States but Mistral 5 Flash of France.

### For Models You Can Keep at Hand, the Distance Was 11 Months

On December 22, 2026, Epoch AI published a different distance.<br/>
It measured how many months open-weight models under 40 billion parameters, small enough to fit on a laptop with 48GB of memory, trail the frontier.

| What Epoch AI measured | Lag behind the frontier |
|---|---|
| The most capable open-weight models (published May 29, 2026) | 4 months on average |
| Open-weight models that fit on a laptop (published December 22, 2026) | 11.2 months on average (90% confidence interval: 9.8 to 12.2 months) |

The second distance is also growing. By Epoch AI's calculation, it went from 6.3 months in January 2024 to 16.2 months in December 2026.

This chapter's proposition was that the gap stabilized at a level of a few months.<br/>
That proposition holds for the most capable open-weight models. As Chapter 3 shows, those do not run on an individual's own machine.<br/>
**For models that do run at hand, the distance is not a few months but about a year. And it is growing.**

*The two lags use the same capability index (ECI) but differ in calculation method and period. No meaning should be attached to the seven-month difference between them. Artificial Analysis values are those displayed on the morning of December 28, 2026 (Japan time). Kimi K3.2 Flash (44) and MiniMax M4 (43) are not in the table because their weights have not been released (Addendum 6 to Chapter 4).*

### References

1. Epoch AI, “Open-weight models lag state-of-the-art by around 3 months on average” (October 30, 2025; average 3.5-month lag / 7-point ECI gap from January 2023 to October 2025)
   <https://epoch.ai/data-insights/open-weights-vs-closed-weights-models>
2. Epoch AI, “Open models lag state-of-the-art closed models by 4 months” (May 29, 2026; average four-month lag / eight-point ECI gap from January to May 28, 2026 / six months under stricter criteria)
   <https://epoch.ai/data-insights/open-closed-eci-gap>
3. UK AI Security Institute, “Frontier AI Trends Report” (July 2026; four months by AA Index / eight months by METR time horizon)
   <https://www.aisi.gov.uk/frontier-ai-trends-report>
4. Stanford HAI, “Technical Performance | The 2025 AI Index Report” (Chatbot Arena gap: 8.04% in January 2024 → 1.70% in February 2025)
   <https://hai.stanford.edu/ai-index/2025-ai-index-report/technical-performance>
5. Moonshot AI, “Kimi K3 Tech Blog” (2.8T total parameters / 104B active / Stable LatentMoE with 16 of 896 experts active / Kimi Delta Attention / one-million-token context)
   <https://www.kimi.com/blog/kimi-k3>
6. DeepSeek, “DeepSeek-V4-Pro” (1.6T / 49B active / one-million-token context)
   <https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro>
7. Meituan Technology, “LongCat-2.0 Officially Released” (June 30, 2026; 1.6T / average 48B active / entire pipeline completed on domestic computing clusters)
   <https://tech.meituan.com/2026/06/30/LongCat2.0.html>
8. MiniMax, “MiniMax M3”
   <https://www.minimax.io/models/text/m3>
9. zai-org, “GLM-5” (Terminal-Bench 2.1: 81.0 / SWE-bench Pro: 62.1)
   <https://github.com/zai-org/GLM-5>
10. OpenAI, “Introducing gpt-oss” (Apache 2.0 / 117B, 5.1B active)
    <https://openai.com/index/introducing-gpt-oss/>
11. Artificial Analysis, “Llama 4 Maverick” (402B / 17B active / Index 14)
    <https://artificialanalysis.ai/models/llama-4-maverick>

(Added on September 25, 2026)<br/>
12. Nathan Lambert (Interconnects), “The current balance of power in open models” (September 21, 2026; prepared remarks for a Congressional briefing / Chinese open-weight models about 2–5 months behind the closed frontier, U.S. open-weight models about 6–9 months)
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

(Added on October 19, 2026)<br/>
13. Meta, "Muse Spark Open" (October 15, 2026; "the most capable US open-weight model to date" / 816B total parameters, 42B active / one-million-token context)
    <https://research.meta.ai/blog/muse-spark-open>
14. Meta, "meta-models/Muse-Spark-Open-816B-A42B," official Hugging Face model card (816B total / 42B active / 1M tokens / natively multimodal / lists Artificial Analysis Intelligence Index 39)
    <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>
15. Artificial Analysis, "Muse Spark Open," "gpt-oss-120b," "Llama 4 Maverick" (Intelligence Index v4.3.2: Muse Spark Open (Xhigh) 39 / gpt-oss-120b (High) 12 / Llama 4 Maverick 9; accessed October 19, 2026)
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/gpt-oss-120b>
    <https://artificialanalysis.ai/models/llama-4-maverick>
16. Nathan Lambert (Interconnects), "Meta shakes up the frontiers, open and closed" (October 17, 2026; assessment that the gap between the best American and Chinese open models has, in many ways, been reduced roughly by half)
    <https://www.interconnects.ai/p/meta-shakes-up-the-frontiers-open>

(Added on December 5, 2026)<br/>
17. Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5" (October 27, 2026; **"The open weights gap widens from 3 points to 12"** / Kimi K3.1 Pro (weights not yet released) 46 / top released weights: DeepSeek V4.1 Flash 1017 (max) and GLM-5.3 (max) at 32 / leader Claude Opus 5.5 at 58)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5>
18. Artificial Analysis, "LLM Leaderboard," "Comparison of Open Source Models" (Intelligence Index v5.0.2: Claude Fable 5.2 (Max) 65 / Kimi K3.1 Pro 47 / Amazon Ergo 38 / Tencent Hy4 35 / DeepSeek V4.1 Flash 1017 (Max) 32 / Inkling 2 Small 31 / Muse Spark Open (Xhigh) 25 / gpt-oss-120b (High) 4; accessed December 5, 2026)
    <https://artificialanalysis.ai/leaderboards/models>
    <https://artificialanalysis.ai/models/open-source>
19. Nathan Lambert (Interconnects), "Artificial Analysis v5 and the benchmarker's dilemma" (October 28, 2026; the previous version flattered open-weight models too strongly / the gap is largest on science evaluations)
    <https://www.interconnects.ai/p/artificial-analysis-v5-and-the-benchmarkers>

(Added on December 27, 2026)<br/>
20. Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5.1" (December 18, 2026; Kimi K3.1 Pro 43, 19 points behind the leader, vs. 18 in v5.0.2)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1>
21. Artificial Analysis, "LLM Leaderboard," "Comparison of Open Source Models" (Intelligence Index v5.1.1: Claude Opus 5.6 (Max) 65 / Kimi K3.1 Pro 43 / DeepSeek V4.1 Flash 1214 (Max) 40 / GLM-5.4 (Max) 37 / Mistral 5 Flash (Max) 37 / Amazon Ergo 35 / Tencent Hy4 32 / Inkling 2 Small 28; accessed December 28, 2026)
    <https://artificialanalysis.ai/leaderboards/models>
    <https://artificialanalysis.ai/models/open-source>
22. Artificial Analysis, "Mistral 5 Flash scores 40 on the Intelligence Index, the leading open weights model developed outside China" (December 17, 2026; value on v5.0.2)
    <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>
23. Epoch AI, "Laptop-sized open models match frontier 11 months later" (December 22, 2026; under 40 billion parameters / 11.2 months on average, 90% confidence interval 9.8 to 12.2 months / widening from 6.3 months in January 2024 to 16.2 months in December 2026)
    <https://epoch.ai/data-insights/laptop-open-models-eci-gap>

<br/>

---
# Chapter 2: Who Measured That Number?

There are numbers now circulating worldwide about Kimi K3.<br/>
Terminal-Bench 2.1. GPQA-Diamond. DeepSWE. An advantage in GPU-kernel optimization.<br/>
Who measured them?

The answer is simple: **mostly Moonshot itself.**

## Five Categories Change the Landscape

This book classifies every number and claim into five categories.

| Category | Definition | Examples |
|---|---|---|
| **[Independent Primary]** | Academic papers, independent evaluators, public agencies, government documents | Epoch AI, Artificial Analysis, Vals AI, AISI, the text of executive orders |
| **[Interested Party]** | Announcements and self-reported benchmarks from the company being evaluated | Moonshot’s official blog, Anthropic’s official releases |
| **[Stakeholder]** | Communications from actors who benefit if the number is favorable | VC research, market estimates from organizations with portfolio exposure |
| **[Reporting]** | News organizations reporting from primary materials and interviews | Reuters, Tom’s Hardware |
| **[Discourse]** | Opinions and forecasts without primary data | Blogs, analyst essays |

Once this classification is applied, the Kimi K3 landscape changes.

Only four points can be confirmed through **[Independent Primary]** sources:

* Artificial Analysis: Intelligence Index **57**, **4th of 189 models**; Fable 5 scored 60 and GPT-5.6 Sol scored 59
* Vals AI: Vals Index **74.70% (±0.96)**, **2nd of 38 models**
* Arena.ai (Frontend Code Arena): **1st place**, ahead of Fable 5
* Artificial Analysis / Vals AI: **weights unreleased / license shown as Proprietary**

Nearly everything else remains **[Interested Party]** reporting:

* 2.8 trillion parameters, 104B active, 16 of 896 experts active, Kimi Delta Attention
* The claim that K3 outperformed Opus 4.8 and GPT-5.6 Sol on GPU-kernel optimization benchmarks
* The deployment recommendation of at least 64 accelerators
* The scheduled release of all weights on July 27
* API pricing of $3/$15, with cached input at $0.30

The most symbolic example is the DeepSWE Leaderboard.<br/>
K3 is listed in third place with a score of 67.5%.<br/>
But the same page says: **Verified 0 / Self-reported 9**.<br/>
All nine listed entries are self-reported; none are verified.<br/>
**Appearing on a leaderboard and being verified are different things.**

## The Company Itself Says It Did Not Surpass the Frontier

Here, an intriguing reversal occurs.

Moonshot’s technical blog claims an advantage on internal benchmarks such as GPU-kernel optimization,<br/>
but assesses that **K3’s overall performance remains below Claude Fable 5**.<br/>
In other words, the strongest voices saying “K3 beat Fable 5” are not Moonshot’s.<br/>
They belong to **the media and the discourse that followed**.

Independent measurements support this distinction.<br/>
Artificial Analysis and Vals AI position K3 as one of the strongest open-weight models in the world and close to the frontier,<br/>
but not as a model that has surpassed the frontier overall.<br/>
Its first-place finish in Frontend Code Arena is real, but it concerns **the specific task of building web interfaces**.

**A first-place result on one task was read as an overall reversal.**<br/>
That was the largest misreading of July 2026.

```mermaid
graph TD
    A["Kimi K3<br/>Announced 2026/7/16–17"] --> B["[Interested Party]<br/>──────<br/>Moonshot official blog<br/>'Below Fable 5 overall'"]
    A --> C["[Independent Primary]<br/>──────<br/>AA Index 57 / 4th<br/>Vals Index 74.70% / 2nd<br/>1st in Frontend Arena"]
    A --> D["[Reporting]<br/>──────<br/>'Approaches Fable 5'<br/>'Outperforms Fable 5'"]
    D --> E["[Discourse]<br/>──────<br/>'China beat Claude'"]
    B --> F{"What remains as fact<br/>──────<br/>One of the world's strongest<br/>open-weight models<br/>but 4th overall"}
    C --> F
    E -.->|"Conclusion propagates<br/>without verification"| G["Markets · investment decisions · strategy"]
    F -.->|"The path that should be taken"| G

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## Do Not Call the Unverifiable “Verified”

There is one more decisive fact.<br/>
In the research for this book, **I found no report in which an independent third party deployed K3’s complete weights in its own environment<br/>
and rigorously measured inference cost, effective VRAM consumption, and latency.**

The reason is simple: **the weights had not yet been distributed.**<br/>
Until their July 27 release, independent verification at the hardware layer was physically impossible.

That means every practical evaluation of K3 currently in circulation depends on either:<br/>
(1) Moonshot’s own reporting, or (2) measurement through an API operated by Moonshot.

**Measuring through an API is not measuring the model.<br/>
It is measuring a composite of the model and the operations of the provider serving it.**

This is not a trivial distinction.<br/>
Quantization settings, batching, routing, caching—outsiders cannot know what happens behind the API.<br/>
Only when the weights are in hand does the measurement become a measurement of the model itself.

## Measurement Immaturity Is the Industry’s True Condition

As Chapter 1 showed, different evaluators can measure the same phenomenon and produce answers that differ by a factor of two.<br/>
As this chapter has shown, leaderboard placement does not imply verification.<br/>
And the most basic form of verification—obtaining the weights and running them—has not yet been possible for anyone.

**This industry still lacks the means to measure accurately what it has built.**

Yet the numbers move.<br/>
Capital moves, strategy moves, and regulatory debate moves.<br/>
Unverifiable numbers become assumptions without ever being verified.

That is why every chapter that follows makes the classification explicit.<br/>
Who measured it? Does that person benefit if the number is large?<br/>
**Continuing to ask those two questions is the only form of intellectual honesty currently available in this field.**

The next chapter directs that honesty toward the harshest fact of all:<br/>
even if the weights are released on July 27, can you run them?

## Addendum (September 25, 2026): The Ruler Was Rewritten

(Added on September 25, 2026)<br/>
This chapter stated that Kimi K3’s Intelligence Index score was 57.<br/>
As of September 2026, the same Artificial Analysis page shows Kimi K3 (max) at **44**.<br/>
Kimi K3 did not get weaker. **The ruler was rewritten.**

Between July and September, Artificial Analysis revised its Intelligence Index four times.<br/>
On August 6, v4.1.1 replaced the grader models, and Kimi K3’s score moved from 57 to 60.<br/>
On September 4, v4.2 added work-like evaluations (AA-Briefcase, GDP.pdf) and removed the saturated GPQA Diamond.<br/>
On September 7, v4.3 upgraded Terminal-Bench from 2.1 to 4.0 and replaced τ³-Banking with AutomationBench-AA.<br/>
After v4.3.2 on September 19, the score currently displayed is 44.<br/>
The share of the index weighted on private question sets rose from 20% in v4.1 to 45% in v4.3.

The revisions lowered the top scores as well.<br/>
Fable 5, at 60 in v4.1, stood at 50 in v4.3; GPT-5.6 Sol went from 59 to 47.<br/>
**57 and 44 cannot be compared. What can be compared is the gap within the same version.**<br/>
In v4.1, Kimi K3 trailed Fable 5 by 3 points; in the v4.3 series, by 6.<br/>
As the weight on private, work-like tasks increased, the gap widened.

Moreover, each time it revises the index, Artificial Analysis recalculates previously published values under the new version.<br/>
The page this book consulted in July now shows 44 at the same URL.<br/>
**The number displayed is not the number measured on that day; it is the number re-measured with today’s ruler.**<br/>
All Artificial Analysis values cited in this book—Kimi K3’s 57, gpt-oss-120b’s 24, Llama 4 Maverick’s 14, and the cost-per-task comparison—are v4.1 values as of July 2026. The four-month lag that AISI calculated on this index is likewise based on the version in use at that time.

This chapter’s proposition holds here as well.<br/>
**Even an index with the same name from the same organization becomes a different number when its version changes.**<br/>
When citing a number, one must state not only who measured it, but also when, and under which version.

## Addendum 2 (December 5, 2026): The Ruler Was Rewritten Once More

(Added on December 5, 2026)<br/>
Addendum 1 recorded that Artificial Analysis revised the Intelligence Index four times between July and September, raising the share of private test sets from 20% to 45%.<br/>
On October 27, 2026, the company announced v5. **The ruler was rewritten once more.**

The revision made the following changes:

* **Added**: FrontierCode 2.0 (Cognition's private real-world coding evaluation) and Terminal-Bench-Science (70 science tasks performed in a terminal)
* **Replaced**: Humanity's Last Exam with HLE-Diamond; CritPt with CritPt v2, a private 40-question set
* **Removed**: GDPval-AA v2.1, SciCode, AA-LCR v1.1
* **Weighting**: four areas—knowledge work, coding, science, and general—at 25% each
* **Private share**: about 60% of the index now uses private test sets or held-out answers

The private share went from 20% in v4.1, to 45% in v4.3, to about 60%.<br/>
The numbers for the same models moved again.

| | v4.3.2 (accessed October 18–19, 2026) | v5.0.2 (accessed December 5, 2026) |
|---|---|---|
| GLM-5.3 (max) | 45 | 32 |
| Muse Spark Open (Xhigh) | 39 | 25 |
| Kimi K3 (max) | 44 | **N/A** |

The Kimi K3 model page now says the model is deprecated and recommends its successor, Kimi K3.1 Pro.<br/>
Its Intelligence Index field reads "N/A."

In the Prologue, this book cited Kimi K3's score of 57. That 57 was displayed as 44 in September; today no number is displayed at all.<br/>
**Kimi K3, the starting point of this book, has no number on the current ruler.**

Addendum 1 recorded that the revision from v4.1 to v4.3 widened the gap between Kimi K3 and Fable 5 from 3 points to 6.<br/>
With the revision to v5, the company's announcement put the gap between the top closed and top open-weight models at 12 points, up from 3 (Addendum 3 to Chapter 1).<br/>
Within this book's records, both revisions that raised the private share also widened the gap.<br/>
This book has not established whether the two facts are causally linked, however. The private share was not the only thing the company changed in its revisions.

This chapter's proposition still holds.<br/>
**When citing a number, state not only who measured it but when, and on which version.**<br/>
And when the version changes, some models stop being measured at all.

## Addendum 3 (December 27, 2026): Three Numbers Vanished from a Three-Week-Old Table

(Added on December 27, 2026)<br/>
Addendum 2 recorded the numbers on v5.0.2.<br/>
On December 18, 2026, Artificial Analysis announced v5.1, 52 days after it announced v5.

The revision made the following changes:

* **Replaced**: the physics evaluation, from CritPt v2 to FrontierPhysics
* **Upgraded**: AutomationBench-AA to 1.5, and GDP.pdf to v1.1
* **Weights**: the split among the four categories is unchanged. The evaluations that use private tests still add up to 60%

According to the company, scores fell by about 3 points on average.<br/>
The models are the same. What changed was the test.

| | v5.0.2 (accessed December 5, 2026) | v5.1.1 (accessed December 28, 2026) |
|---|---|---|
| Kimi K3.1 Pro | 47 | 43 |
| MiniMax M4 | 47 | 43 |
| GLM-5.4 | 42 | 37 |
| Amazon Ergo | 38 | 35 |
| DeepSeek V4.1 Flash 1017 | 32 | 31 |
| GLM-5.3 | 32 | **N/A** |
| Muse Spark Open | 25 | **N/A** |
| gpt-oss-120b | 4 | **N/A** |

Addendum 2 wrote that Kimi K3, the starting point of this book, had lost its number.<br/>
This time, three models from the December 5 tables lost theirs. For one of them, Muse Spark Open, little more than two months have passed since its weights were released.

One practical caution follows.<br/>
**A company that chose a model by its score may find, weeks later, that the score can no longer be looked up.**<br/>
To keep a record of why a model was chosen, keep the version and the date along with the score.

### References

1. Artificial Analysis, “Kimi K3 – Intelligence, Performance & Price Analysis” (Intelligence Index 57 / weights not publicly available)
   <https://artificialanalysis.ai/models/kimi-k3>
   (Added on September 25, 2026)<br/>
   Value as of July 18, 2026 (v4.1). As of September 2026, the same URL displays values recalculated under v4.3.2.
   (Added on December 5, 2026)<br/>
   As of December 5, 2026, the same URL displays the Intelligence Index as "N/A" (v5.0.2).
2. Artificial Analysis, “AI Model & API Providers Analysis” (Fable 5 = 60 / GPT-5.6 Sol = 59 / Kimi K3 = 57)
   <https://artificialanalysis.ai/>
   (Added on September 25, 2026)<br/>
   Value as of July 18, 2026 (v4.1). As of September 2026, the same URL displays values recalculated under v4.3.2.
3. Vals AI, “Kimi K3” (Vals Index 74.70% ±0.96 / 2nd of 38 / License type: Proprietary)
   <https://www.vals.ai/models/kimi_kimi-k3>
4. LLM Stats, “DeepSWE Leaderboard” (K3 67.5%, 3rd / **Verified 0 / Self-reported 9**)
   <https://llm-stats.com/benchmarks/deepswe>
5. Moonshot AI, “Kimi K3 Tech Blog: Open Frontier Intelligence” (claims of superiority on internal benchmarks and self-assessment that overall performance remains below Fable 5)
   <https://www.kimi.com/blog/kimi-k3>
6. Tom’s Hardware, “China’s 2.8-trillion-parameter Kimi K3 beats Claude Fable 5 in Frontend Code Arena benchmark” (July 2026)
   <https://www.tomshardware.com/tech-industry/artificial-intelligence/moonshot-releases-2-8-trillion-parameter-kimi-k3>

(Added on September 25, 2026)<br/>
7. Artificial Analysis, “Kimi K3 achieves #3 in the Artificial Analysis Intelligence Index, comparable to Opus 4.8 and GPT-5.5” (July 17, 2026; Intelligence Index 57 / v4.1)
   <https://artificialanalysis.ai/articles/kimi-k3-achieves-3-in-the-artificial-analysis-intelligence-index-comparable-to-opus-4-8-and-gpt-5-5>
8. Artificial Analysis, “Launching v4.1.1 of the Artificial Analysis Intelligence Index” (August 6, 2026; grader-model and τ³-Banking updates / Opus 5 leads at 63)
   <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-1-1>
9. Artificial Analysis, official X post (August 18, 2026; GLM-5.3 scores 60, tying Kimi K3 at 60)
   <https://x.com/ArtificialAnlys/status/2089830890709135426>
10. Artificial Analysis, “Announcing Artificial Analysis Intelligence Index v4.2” (September 4, 2026; adds AA-Briefcase and GDP.pdf / removes GPQA Diamond / 40% private-test weighting, double v4.1)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-2>
11. Artificial Analysis, “Announcing the Artificial Analysis Intelligence Index v4.3” (September 7, 2026; Terminal-Bench 4.0 / AutomationBench-AA / 45% private-test weighting / Fable 5 = 50, GPT-5.6 Sol = 47)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>

(Added on December 5, 2026)<br/>
12. Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5" (October 27, 2026; added FrontierCode 2.0 and Terminal-Bench-Science / replaced with HLE-Diamond and CritPt v2 / removed GDPval-AA v2.1, SciCode, AA-LCR v1.1 / four areas at 25% each / about 60% private test sets or held-out answers)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5>
13. Artificial Analysis, "GLM-5.3," "Muse Spark Open," "Kimi K3" (Intelligence Index v5.0.2: GLM-5.3 32 / Muse Spark Open 25 / Kimi K3 shown as "N/A" and deprecated; accessed December 5, 2026)
    <https://artificialanalysis.ai/models/glm-5-3>
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/kimi-k3>

(Added on December 27, 2026)<br/>
14. Artificial Analysis, "Announcing Artificial Analysis Intelligence Index v5.1" (December 18, 2026; CritPt v2 replaced by FrontierPhysics / AutomationBench-AA 1.5 / GDP.pdf v1.1 / scores about 3 points lower on average / category weights unchanged)
    <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1>
15. Artificial Analysis, individual model pages (Intelligence Index v5.1.1: GLM-5.3, Muse Spark Open, and gpt-oss-120b show "N/A" / DeepSeek V4.1 Flash 1017 shows 31; accessed December 28, 2026)
    <https://artificialanalysis.ai/models/glm-5-3>
    <https://artificialanalysis.ai/models/muse-spark-open>
    <https://artificialanalysis.ai/models/gpt-oss-120b>
    <https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017>

<br/>

---

# Chapter 3: The Open Door That Weighs 1.7 Terabytes

The term “open weight” contains a promise:<br/>
that anyone can download the model and run it in their own environment.<br/>
That promise collapses in front of 2.8 trillion parameters.

## The Number 64

Moonshot’s official blog states that inference efficiency benefits from a large high-bandwidth communication domain,<br/>
and therefore **recommends deployment on a supernode composed of at least 64 accelerators**.

This is not a luxurious recommendation for users chasing maximum performance.<br/>
It is **close to a practical minimum**.<br/>
Moreover, Moonshot implemented quantization—MXFP4 weights and MXFP8 activations—from the SFT stage onward.<br/>
In other words, **even after compression, the model still calls for 64 accelerators**.

We can estimate the physical size of the weights arithmetically from the total parameter count.<br/>
Approximately **5.6 TB** in BF16. **2.8 TB** even in INT8. About **1.4 TB** pushed to INT4.<br/>
These are estimates derived from Moonshot’s reported total parameter count;<br/>
the required configuration varies depending on how all MoE experts are stored and what quantization the official implementation supports.<br/>
But one fact does not change.<br/>
**This is not the kind of model that runs on a single consumer GPU.**

Then, on July 27, 2026, the weights were in fact released.<br/>
The distribution format was MXFP4—the very quantization Moonshot had baked in from the training stage.<br/>
The reported file size was **1.56 TB**.

MXFP4 costs roughly 4.25 bits per parameter once block scales are included,<br/>
which puts 2.8 trillion parameters at about 1.49 TB. Allowing for embeddings and the vision encoder<br/>
retained at higher precision, the measured 1.56 TB is arithmetically consistent.<br/>
**It landed just above the ~1.4 TB this chapter had estimated for INT4.**

## Sparsity Does Not Reduce the Storage Requirement

One misconception must be resolved here.<br/>
K3 activates only 16 of its 896 experts.<br/>
Its active parameter count is 104B—roughly 3.7% of the total.<br/>
It is natural to think: “Doesn’t that make it lightweight?”

But sparsity reduces **computation**, not the **memory footprint**.<br/>
Because the experts invoked depend on the input, **all 896 must remain available locally**.<br/>
The computation is efficient. The storage requirement remains 1.4–5.6 TB.

Sparsity makes inference cheaper. It does not make entry cheaper.

```mermaid
graph TD
    A["Executability of open weights<br/>──────<br/>As capability rises, fewer actors can reach it"] --> B["~3B class<br/>──────<br/>Runs on smartphones<br/>Anyone can possess it"]
    A --> C["Tens-of-billions class<br/>──────<br/>Workstations / laptops<br/>Individuals and small teams"]
    A --> D["Trillion-parameter class<br/>──────<br/>DeepSeek V4 Pro / LongCat 2.0<br/>Data centers"]
    A --> E{"2.8T parameters<br/>Kimi K3<br/>──────<br/>64+ accelerators<br/>Approx. 5.6 TB in BF16"}
    E --> F["Actors able to self-host<br/>──────<br/>Only well-capitalized<br/>data centers / cloud providers"]
    E --> G["Everyone else<br/>──────<br/>Moonshot API<br/>or third-party hosting"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#BFD9E6,stroke:#BFD9E6,color:#0A0D10
    style C fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style G fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

## A Proposition I Wrote Breaks Here

On March 1, 2026, I published a book titled *The Edge of Intelligence*.<br/>
Its central proposition was: **the marginal cost of on-device AI is zero.**<br/>
A $20 monthly subscription becomes an optional luxury when equivalent AI runs free on your own device.<br/>
Consumers therefore move irreversibly toward on-device AI.

That proposition is **true for small models such as Nanbeige 4.1 3B**.<br/>
For Kimi K3, it is **false**.

Marginal cost falls to zero only when you can place the weights in your own environment.<br/>
If you cannot, Moonshot sets the marginal cost.<br/>
$3 per million input tokens and $15 per million output tokens—pricing in the GPT-5.6 Terra range, and **not cheap**.

**Open weights are not monolithic.**<br/>
They are stratified by executability: the higher the layer, the greater the capability and the fewer the actors able to reach it.<br/>
In July 2026, it was the **highest layer** that reached the frontier.<br/>
The layer being democratized and the layer reaching the frontier are not the same layer.

I will break my own proposition myself.<br/>
That, I believe, is the minimum discipline required when writing from primary information.

## Where Is the “Cheap” Part?

Looking across the full pricing landscape reveals another fact.<br/>
Artificial Analysis’s cost-per-task comparison for July 2026 was as follows.

| Model | Cost per task | Classification |
|---|---:|---|
| Claude Fable 5 | **$2.75** | Proprietary |
| GPT-5.6 Sol | **$1.04** | Proprietary |
| **Kimi K3** | **$0.94** | Open weight (planned) |
| GLM-5.2 | **$0.47** | Open family |
| DeepSeek V4 Pro | **$0.04** | Open weight |
| Llama 4 Maverick | **$0.03** | Open family |

*The classification "open weights (planned)" reflects the state as of July 18, 2026. K3's weights were released on July 27.*

K3 costs roughly one-third as much as Fable 5, but **23 times** as much as DeepSeek V4 Pro.<br/>
“Open weight” does not mean “cheap.”<br/>
**A frontier-class premium has emerged within open weights themselves.**

This is the economic face of Privileged Open.<br/>
A company promises to release the weights while selling practical access to their capability through a paid API.<br/>
DeepSeek sells at $0.04; K3 sells at $0.94.<br/>
Both call themselves “open weight.” **The same term conceals a 23-fold price difference.**

## Even When the Weights Are Released, They Are Not Immediately Usable

The physical wall does not vanish the moment weights are published.<br/>
**It persists afterward, in the form of time.**

Until now, Chinese open-weight releases followed a pattern.<br/>
When the RL run finished, weights appeared within hours—within a week at the latest.<br/>
And the ecosystem knew immediately how to run them.<br/>
Patches for inference engines were sometimes prepared days before release.

With Kimi K3, that pattern is unlikely to hold.

On Interconnects, Florian Brand puts it plainly.<br/>
**Loading the weights alone requires a full node of B300s.**<br/>
Getting the model into a fine-tunable state will take substantial engineering and time.

Nathan Lambert reframes this as a question of the time gap.<br/>
Closed labs complete this optimization behind the scenes before announcing a model.<br/>
In doing so, they **manipulate the very interval that gets observed as a performance gap.**<br/>
Open-weight advocates have long argued that the gap should be measured only from the moment a closed model becomes available.

Now the same dynamic has appeared on the open side.<br/>
**Between the release of weights and their becoming usable, an interval on the order of a month can open up.**<br/>
Kimi's inference API is already overwhelmed—demand has outrun supply, and it is failing.<br/>
The model has been published, and it is not diffusing.

Here lies the practical consequence of this book's proposition.<br/>
**The date of publication and the date of arrival are different dates.**<br/>
And what determines the interval between them is neither license nor politics, but **whether you own the hardware to run it.**

For an organization that can buy 64 accelerators, that interval is short.<br/>
For one that cannot, it is, in practice, infinite.

## The Open Door—and Its Weight

On July 27, the weights may be released.<br/>
The door will open. Everyone will be told they may enter.

But beyond the door lies 1.4–5.6 terabytes of mass,<br/>
64 accelerators, and the capital required to purchase them.<br/>
**Release does not mean the distribution of capability.**

The wall of physics is neither malice nor conspiracy.<br/>
It simply exists. No one bars the way, yet almost no one can pass.<br/>
This is the first face of Privileged Open.

The next chapter examines the second:<br/>
even if the door opens, **no one yet knows the conditions under which they are allowed to enter**.

## Addendum (July 28, 2026): The Door Opened

This chapter was written on July 18, 2026.<br/>
On July 27, Moonshot released the weights as promised.<br/>
What follows records which of this chapter's predictions held, and which did not.

### What held, 1: The size

The distribution format was MXFP4. The reported file size was **1.56 TB**.<br/>
Of the three arithmetic estimates this chapter offered—approximately 5.6 TB in BF16, 2.8 TB in INT8, and 1.4 TB in INT4—<br/>
**the measured value landed just above the INT4 figure.**<br/>
The fact that quantization had been built in from the training stage shows up directly in the distribution size.

### What held, 2: The number 64

Moonshot's recommended configuration did not change after the weights were released.<br/>
A supernode of 64 or more high-bandwidth interconnected accelerators.<br/>
**The weights were distributed, and the requirement to run them did not fall by a single bit.**

### What held, 3: Release date and arrival date are different dates

The download count displayed on the official Hugging Face model page is **2,850**.<br/>
That is the figure for the largest open-weight model in the world, immediately after release.<br/>
**The door opened. Fewer than three thousand passes have been recorded.**

### What was not predicted

After the release, discrepancies appeared across the reporting.<br/>
One technical outlet reported the download size as "approximately 594 GB" and the minimum configuration as "8× H100 80GB."<br/>
But 594 GB corresponds to roughly 1.7 bits per parameter, which is impossible under MXFP4.<br/>
And eight H100s total 640 GB of memory—**1.56 TB of weights will not fit at all.**

This is not anyone's negligence.<br/>
**Those who lack the hardware to run a model also lack the means to judge whether it runs.**<br/>
This chapter argued that release date and arrival date are different dates.<br/>
What the release revealed was a fact one step earlier than that.<br/>
**Those who cannot arrive misreport the very possibility of arrival.**

*The download count is the value displayed on the official Hugging Face page (Downloads last month), retrieved the day after the weights were released. The aggregation window should be interpreted with care.*


## Addendum 2 (August 17, 2026): The Height of the Wall Is Not Proportional to Scale

This chapter argued the physical barrier on the premise of a single figure: 2.8 trillion parameters.<br/>
On August 14, 2026, data emerged that counts against that premise.

### Equivalent Performance at One-Quarter the Scale

Z.ai announced GLM-5.3.<br/>
Its official developer documentation positions the model this way:<br/>
**its programming and agent capabilities are on par with Claude Fable 5.**

The base model is identical to GLM-5.2. Z.ai states explicitly that every improvement comes from post-training.<br/>
GLM-5.2 is roughly 744B—**about one-quarter of Kimi K3's 2.8 trillion parameters.**

This chapter described the number 64 as close to a minimum requirement.<br/>
That judgment stands. Moonshot's recommended configuration has not moved since the weights were published.<br/>
But the premise this chapter left implicit—**that frontier-grade performance requires frontier-grade mass**—<br/>
now requires a qualification.

### Where Did the Physical Barrier Go?

That said, GLM-5.3's runtime requirements cannot currently be verified.<br/>
**The weights have not been published.**

As of August 17, 2026, Z.ai's official developer documentation lists the API as "coming soon,"<br/>
and the path to Hugging Face still reads "Coming Soon."<br/>
Neither checkpoint sizes by quantization format nor a minimum GPU configuration exists officially.

What can be said about GLM-5.3 today is therefore limited to two things:<br/>
**the scale is smaller, and the performance is self-reported as high.**<br/>
Whether the physical barrier has come down, **no one can yet measure.**

This chapter carries forward a discipline from Chapter 2.<br/>
A self-reported benchmark is not an independent measurement.<br/>
Every GLM-5.3 score was produced on Z.ai's own harness.

### Modality: The Variable That Went Unnoticed

The official documentation records GLM-5.3's input and output modalities as **Text / Text**.<br/>
Kimi K3, by contrast, is listed on its official model card as **Text, Image**—natively multimodal.

Under the same phrase "frontier-grade," the kinds of information the models can handle differ.<br/>
A comparison of scale does not capture that difference.<br/>
**What drew level at one-quarter the size did so along a single axis: text.**

*Z.ai has not published a parameter count specific to GLM-5.3. The only official statement is that it uses the same base model as GLM-5.2. Figures such as 743B, 744B, roughly 750B, and 753B are in circulation, but each derives from a different source within the GLM-5 family. The figure of roughly 744B used in this addendum is the published value for GLM-5.2.*

## Addendum 3 (October 18, 2026): The Height of the Wall Can Now Be Measured

(Added on October 18, 2026)<br/>
Addendum 2 wrote that only two things could be said about GLM-5.3: that it is smaller, and that its performance is self-reported as high.<br/>
Both have since become measurable.

### The Weights Came Out in Two Weeks

On August 27–28, 2026, Z.ai published the GLM-5.3 weights on Hugging Face.<br/>
The official model card lists a total of **753B** parameters. The figure of roughly 744B used in Addendum 2 was the published value for GLM-5.2; a figure specific to GLM-5.3 was confirmed here for the first time.<br/>
The distribution consists of 141 safetensors shards, and the repository totals **756 GB**. The tensor types are a mix of BF16, F8_E4M3, and F32.

Kimi K3: 2.8 trillion parameters, 1.56 TB in MXFP4.<br/>
GLM-5.3: 753B parameters, 756 GB in mixed FP8.<br/>
**One-quarter the scale, and roughly half the storage.**

The official model card gives no minimum GPU configuration.<br/>
There is no official recommended configuration for GLM-5.3 equivalent to the "number 64" this chapter discussed.

### On the Same Ruler, One Point Apart

The "self-reported" qualification that Chapter 2 placed is resolved here as well.<br/>
Artificial Analysis's Intelligence Index (v4.3.2) shows GLM-5.3 (max) at **45** and Kimi K3 (max) at **44**.<br/>
Under independent measurement, a model one-quarter the size has drawn level with the largest open-weight model, **one point apart.**

The modality gap that Addendum 2 pointed out, however, remains.<br/>
Artificial Analysis's figure is a text metric, and GLM-5.3's input is still text only.

### A Third Data Point: DeepSeek V4.1 Flash

On September 10, 2026, DeepSeek published "DeepSeek-V4.1-Flash" on Hugging Face.<br/>
According to the official model card, it is a multimodal Mixture-of-Experts model with a 552B backbone, activating 8B parameters per token during prefill and 16B during decode, with a one-million-token context. The license is MIT.<br/>
On October 17, its successor, "DeepSeek-V4.1-Flash-1017," was published under the same MIT license.

On the same ruler, V4.1 Flash (max) scores **39**. It does not reach GLM-5.3's 45 or Kimi K3's 44.<br/>
But placing the three side by side shows one trend.

| | Total parameters | Distribution size | Intelligence Index (v4.3.2) | License |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56 TB (MXFP4) | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756 GB (mixed FP8) | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | Unconfirmed | 39 | MIT |

The implicit premise of this chapter—that frontier-grade performance requires frontier-grade mass—was qualified in Addendum 2.<br/>
In Addendum 3, that qualification is backed by independent measurement.<br/>
**The physical wall is not proportional to scale. But it has not disappeared.**<br/>
Neither 753B nor 552B is a number that runs locally.

*Regarding the total parameter count of DeepSeek-V4.1-Flash, the body of the official model card states "552B backbone parameters," while the card's metadata displays "763B params." The body separately lists "Engram conditional memory (196B parameters)." No official explanation of the difference was found. This addendum adopts the 552B figure from the body, which Artificial Analysis also displays. The distribution size is marked "Unconfirmed" in the table because an official total could not be confirmed at the time of writing.*

*Regarding the release date of the GLM-5.3 weights, the Hugging Face commit history shows the initial commit at August 27, 17:16 (display time zone unknown), titled "Initial commit 0828." Reporting (The New Stack, August 28, 2026) gives the release date as August 28. This addendum treats it as August 27–28. The statement attributed to Z.ai that it "conducted two additional weeks of comprehensive safety evaluations" is quoted by that report from an X post by a Z.ai staff member; this book has not directly verified the primary source.*

## Addendum 4 (October 19, 2026): The Party Itself Wrote That It Runs on a Desktop

(Added on October 19, 2026)<br/>
Addendum 3 wrote of GLM-5.3 and DeepSeek V4.1 Flash: "Neither 753B nor 552B is a number that runs locally."<br/>
On October 15, 2026, Meta wrote that an 816B model runs on a desktop.

### A Fourth Data Point: Muse Spark Open

The weights of Muse Spark Open are distributed on Hugging Face as 65 safetensors shards.<br/>
The tensor types are BF16 and F32, and the safetensors total **about 1.64 TB** (1,644,333,393,864 bytes).<br/>
Another door, close in weight to the "1.7 terabytes" in this chapter's title, has opened.

Its total parameter count is about 30% of Kimi K3's. Yet its distribution size exceeds the 1.56 TB of Kimi K3, which was distributed in MXFP4.<br/>
**Scale and file weight can invert, depending on the precision of distribution.**

| | Total parameters | Distribution size | Intelligence Index (v4.3.2) | License |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56 TB (MXFP4) | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756 GB (mixed FP8) | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | Unconfirmed | 39 | MIT |
| **Muse Spark Open** | **816B** | **1.64 TB (BF16)** | **39** | **Muse Model License** |

### Execution Requirements Stated by the Party Itself

The official model card states the memory required as "at least 700GB of VRAM for NVFP4 and 2TB for BF16."<br/>
This is an explicit execution requirement from the party itself, the counterpart of the "number 64" this chapter discussed.

Meta's official blog goes further.<br/>
It says the model **runs on a desktop** using two Apple M5 Ultra Mac Studios and MLX—the first model in its class to do so.<br/>
It explains that up to 512 GB of unified memory per Mac Studio, joined across two machines, can be treated as one terabyte in total.

Here, one calculation does not add up.<br/>
The distributed BF16 weights (about 1.64 TB) do not fit within the two machines' combined one terabyte.<br/>
What fits is the roughly 700 GB class for NVFP4 indicated by the model card.<br/>
Yet the weights distributed in this repository are BF16 and F32 only, and **the blog does not state at what precision the model is loaded onto the two machines.**

This addendum has not confirmed that the model runs on a desktop. It is recorded as a statement by the party itself.<br/>
Against Addendum 3's "not a number that runs locally," the party itself has now issued a statement to the contrary.<br/>
**It has been written that the wall came down. But the conditions for getting over it have not yet been written.**

*Regarding the total parameter count of Muse Spark Open, the body of the official model card and Meta's official blog give 816B, while the Hugging Face metadata displays 822,036,529,664 (822B) (BF16 821,906,490,368; F32 130,039,296). No official explanation for the difference could be found. This addendum uses the body figure of 816B. The distribution size is the sum of the sizes of each safetensors file returned by the Hugging Face API (retrieved October 19, 2026).

## Addendum 5 (December 5, 2026): The Weight of the Top Door Did Not Change

(Added on December 5, 2026)<br/>
Addendum 4 added Muse Spark Open as a fourth data point.<br/>
Since then, a fifth and a sixth data point have published their weights.

### A Fifth Data Point: Kimi K3.1 Pro

On October 23, 2026, Moonshot AI launched Kimi K3.1 Pro in its own services and API.<br/>
The weights were published on Hugging Face on November 4, as Moonshot had announced. Access is ungated; no application is required.<br/>
According to the official model card, it is post-trained from Kimi K3, with 2.8 trillion total parameters, 104B active, and a context window of about 1.05 million tokens.

By the values returned by the Hugging Face API, the safetensors are split into 96 files totaling 1,561,293,160,568 bytes—**about 1.56TB**.<br/>
That is the same size as the 1.56TB of Kimi K3 recorded in Addendum 1.<br/>
**The weight of the top door did not change.**

The weights came out 12 days after launch. For Kimi K3, it was 10 days.<br/>
Addendum 1's "release date and arrival date are different dates" repeated itself with the successor model.

### A Sixth Data Point: Amazon Ergo

On December 1, 2026, Amazon released Amazon Ergo.<br/>
According to the official model card, it was developed by Amazon Frontier Model Research (FMR), with 1.1 trillion total parameters, 55B active, and a context window of 1 million tokens.<br/>
It is distributed in three formats—MXFP4, MXFP8, and BF16. By the Hugging Face API's values, the MXFP4 repository is split into 65 files totaling 626,061,868,552 bytes—**about 626GB**.

| | Total parameters | Distribution size | Format | Intelligence Index (v5.0.2) |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8T | about 1.56TB | MXFP4 | 47 |
| Amazon Ergo | 1.1T | about 626GB | MXFP4 | 38 |
| Muse Spark Open | 816B | about 1.64TB | BF16 | 25 |
| GLM-5.3 | 753B | 756GB | BF16 / F8 | 32 |

Amazon Ergo's distribution size is about 40% of Kimi K3.1 Pro's.<br/>
Compared in the same MXFP4 format, it is 40% of the size and scores 38 against 47.

### The Physical Barrier Did Not Move at the Top

Addendum 2 wrote that "the height of the wall is not proportional to scale," and Addendum 3 backed that with independent measurement.<br/>
This addendum adds two facts:

* The top open-weight model held first place at an unchanged 1.56TB
* One step below it, a U.S. model reached 38 at less than half the size

**The physical barrier did not come down at the top. It came down one step below.**

This addendum has not confirmed the official execution requirements of either model.<br/>
What could be confirmed is the distribution size only. Whether a model less than half the size fits on a single machine remains a separate question.

*The release date of the Kimi K3.1 Pro weights is based on Moonshot's announcement and reporting (AICoder, November 4, 2026). The first commit in the Hugging Face repository is dated November 2, 2026 (UTC), before the public release. The Amazon Ergo repository's creation time, per the Hugging Face API, is November 23, 2026 (UTC), also before the release date (December 1). All distribution sizes are the sums of safetensors sizes retrieved from the Hugging Face API on December 5, 2026.*

## Addendum 6 (December 27, 2026): One Step Down, the Door Became One-Sixth as Heavy

(Added on December 27, 2026)<br/>
Addendum 5 wrote that the physical barrier did not come down at the top, but one step below.<br/>
In December, three models released their weights at that lower step.

* **DeepSeek V4.1 Flash 1214** (December 14): 552B, with a distribution size of about 510GB
* **Mistral 5 Flash** (December 17, preview): 422B, with a distribution size of about 258GB
* **GLM-5.4** (December 23): 754B, with a distribution size of about 780GB

Here they are beside the leader, Kimi K3.1 Pro.

| | Total parameters | Distribution size | Approximate memory needed to run (vLLM) | Intelligence Index (v5.1.1) |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8T | about 1.56TB | 1,874GB | 43 |
| Amazon Ergo | 1.1T | about 626GB | 980GB | 35 |
| GLM-5.4 | 754B | about 780GB | 936GB | 37 |
| DeepSeek V4.1 Flash 1214 | 552B | about 510GB | 614GB | 40 |
| Mistral 5 Flash | 422B | about 258GB | 310GB | 37 |

Mistral 5 Flash's distribution size is about one-sixth of Kimi K3.1 Pro's. The difference in score is 6 points.

### The Developer Wrote That Eight Accelerators Are Enough

Addendum 5 could not confirm official execution requirements for Kimi K3.1 Pro or Amazon Ergo.<br/>
This time there is a statement from the developer. Mistral's official model card lists the required hardware as follows.

> 8xH100, 4xH200, 2xB200 or 2xB300

This chapter began with Moonshot's recommendation of 64 or more accelerators.<br/>
Mistral 5 Flash needs eight H100s, or two B200s.<br/>
Sixty-four was a recommended configuration and eight is a required one, so the two cannot simply be divided. Even so, the setting has changed.<br/>
**What used to require a section of a data center now requires a single server.**

### At the Same Weight, the Score Went Up

GLM-5.4 has almost the same total parameter count as its predecessor, GLM-5.3 (754B and 753B).<br/>
On the same version of the ruler (v5.0.2), GLM-5.3 scored 32 and GLM-5.4 scored 42.<br/>
Z.ai attributes this to a structure that runs some of the layers twice (the Loop Transformer).

Z.ai also wrote that GLM-5.4 reaches intelligence "comparable to 2T-3T parameter models." This is a statement by a [party-to-the-claim].<br/>
In independent measurement, the 2.8T Kimi K3.1 Pro scored 43 and GLM-5.4 scored 37.<br/>
**That it came closer has been measured. That it drew level has not.**

### The Barrier Now Has Two Heights

* Reaching the leader (43) still means holding 1.56TB
* If 3 to 6 points below the leader is enough, 258 to 780GB will do

This chapter wrote that openness does not mean the distribution of capability. For the leader, that has not changed.<br/>
**One step down, however, the door has begun to open for companies that own a single server.**<br/>
Whether they may walk through it commercially is decided by the license. That is the subject of Addendum 6 to the next chapter.

*Distribution sizes are the sums of safetensors sizes returned by the Hugging Face API (retrieved December 28, 2026: GLM-5.4 780,238,652,828 bytes; DeepSeek V4.1 Flash 1214 510,296,712,944 bytes; Mistral 5 Flash 258,266,030,870 bytes). The memory figures are the minimums in the official recipes of the inference software vLLM, generally calculated as the size of the weights times 1.2. They are not figures published by the developers, and this book has not tested them on actual machines. The 552B for DeepSeek V4.1 Flash refers to the main model; Hugging Face metadata, which includes attached components, shows 763B.*

### References

1. Moonshot AI, “Kimi K3 Tech Blog: Open Frontier Intelligence” (supernode with 64+ accelerators recommended / MXFP4 weights and MXFP8 activations / Stable LatentMoE with 16 of 896 experts active / API prices of $3 and $15, cached input $0.30)
   <https://www.kimi.com/blog/kimi-k3>
2. Artificial Analysis, “gpt-oss-120b – Intelligence, Performance & Price Analysis” (cost per task: Fable 5 $2.75 / GPT-5.6 Sol $1.04 / Kimi K3 $0.94 / GLM-5.2 $0.47 / DeepSeek V4 Pro $0.04 / Llama 4 Maverick $0.03)
   <https://artificialanalysis.ai/models/gpt-oss-120b>
3. Nathan Lambert & Florian Brand (Interconnects), “Open models recap: more on Kimi K3, Qwen 3.8, Xi’s WAIC speech, distillation, the open-closed gap, and what’s next” (July 22, 2026; loading the weights alone requires a full B300 node; substantial engineering needed to reach a fine-tunable state; Kimi’s API overwhelmed by demand)
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>
4. Satoshi Yamauchi, *The Edge of Intelligence — The Age When AI Runs on Your Device* (Leading.AI / CC BY 4.0)
   <https://github.com/Leading-AI-IO/edge-ai-intelligence>
5. MarkTechPost, “Moonshot AI Releases Kimi K3: A 2.8 Trillion Parameter Open MoE Model With Kimi Delta Attention and 1M Context” (July 16, 2026)
   <https://www.marktechpost.com/2026/07/16/moonshot-ai-releases-kimi-k3-a-2-8-trillion-parameter-open-moe-model-with-kimi-delta-attention-and-1m-context/>
6. Moonshot AI, “moonshotai/Kimi-K3,” official Hugging Face model card (2.8T total parameters / 104B activated / 16 of 896 experts / 1,048,576-token context / MXFP4 weights and MXFP8 activations / recommended engines vLLM, SGLang, TokenSpeed / 2,850 downloads)
   <https://huggingface.co/moonshotai/Kimi-K3>
7. Katsumi Takemoto, “Kimi K3 open-weight release rivals Fable 5: 1.56 TB in MXFP4 format,” PC Watch (July 28, 2026; MXFP4 at 1.56 TB / supernode of 64+ accelerators recommended / Kimi K3 License)
   <https://pc.watch.impress.co.jp/docs/news/2128308.html>
8. Z.AI DEVELOPER DOCUMENT, "GLM-5.3 - Overview" (same base model as GLM-5.2 / 1M context length / 128K maximum output tokens / Text and Text input-output modalities / API "coming soon" / CyberGym 84.5% / ExploitBench 24.4% to 54.4%)
   <https://docs.z.ai/guides/llm/glm-5.3>
9. Moonshot AI, "MoonshotAI/Kimi-K3," official GitHub repository (2.8T total parameters / 104B activated / 16 of 896 experts / 93 layers / Text, Image modality / MXFP4 weights and MXFP8 activations)
   <https://github.com/MoonshotAI/Kimi-K3>
10. Nathan Lambert (Interconnects), "GLM-5.3: How Chinese labs keep stride with the frontier" (August 14, 2026; at roughly 750B it sits at the frontier of agentic coding benchmarks / RL environments cannot simply be distilled)
   <https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride>

(Added on October 18, 2026)<br/>
11. Z.ai, "zai-org/GLM-5.3," official Hugging Face model card (753B params / 141 safetensors shards, repository total 756 GB / tensor types BF16, F8_E4M3, F32 / License: glm-5.3 / initial commit August 27, 2026, "Initial commit 0828")
   <https://huggingface.co/zai-org/GLM-5.3>
12. DeepSeek, "deepseek-ai/DeepSeek-V4.1-Flash," official Hugging Face model card (552B backbone / 8B active in prefill, 16B in decode / Engram conditional memory 196B / 1M context / MIT License / initial commit September 10, 2026)
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
13. DeepSeek, "deepseek-ai/DeepSeek-V4.1-Flash-1017," official Hugging Face model card (MIT License / initial commit October 17, 2026 / benchmarks self-reported)
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>
14. Artificial Analysis, "GLM-5.3," "Kimi K3," "DeepSeek V4.1 Flash" (Intelligence Index v4.3.2: GLM-5.3 (max) 45 / Kimi K3 (max) 44 / DeepSeek V4.1 Flash (max) 39; accessed October 18, 2026)
   <https://artificialanalysis.ai/models/glm-5-3>
   <https://artificialanalysis.ai/models/kimi-k3>
   <https://artificialanalysis.ai/models/deepseek-v4-1-flash>
15. The New Stack, "Z.ai's GLM-5.3 goes open weight, but its new license aims at hyperscalers" (August 28, 2026; quotes a Z.ai staff member's X post on "two additional weeks of comprehensive safety evaluations")
   <https://thenewstack.io/zai-glm-weights-license/>

(Added on October 19, 2026)<br/>
16. Meta, "meta-models/Muse-Spark-Open-816B-A42B," official Hugging Face model card (816B total / 42B active / memory required: at least 700 GB for NVFP4, 2 TB for BF16 / Hugging Face metadata 822B params / 65 safetensors shards totaling 1,644,333,393,864 bytes / tensor types BF16, F32 / License: Muse Model License)
   <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>
17. Meta, "Muse Spark Open" (October 15, 2026; desktop execution on two Apple M5 Ultra Mac Studios with MLX / up to 512 GB of unified memory per machine, one terabyte in total / precision not stated)
   <https://research.meta.ai/blog/muse-spark-open>
18. Artificial Analysis, "Muse Spark Open" (Intelligence Index v4.3.2: Muse Spark Open (Xhigh) 39 / 816B total, 42B active / open weights; accessed October 19, 2026)
   <https://artificialanalysis.ai/models/muse-spark-open>

(Added on December 5, 2026)<br/>
19. Moonshot AI, "moonshotai/Kimi-K3.1-Pro," official Hugging Face model card (post-trained from Kimi K3 / 2.8T total, 104B activated / 1,048,576 tokens / 96 safetensors files totaling 1,561,293,160,568 bytes / gated: false / License: kimi-k3.1-pro / first commit November 2, 2026 (UTC); retrieved December 5, 2026)
    <https://huggingface.co/moonshotai/Kimi-K3.1-Pro>
20. Amazon, "Amazon-FMR/Ergo," official Hugging Face model card (developed by Amazon Frontier Model Research / Release date: December 1, 2026 / 1.1T total, 55B active / 8 of 256 routed experts plus 1 shared / 1M tokens / MXFP4, 65 safetensors files totaling 626,061,868,552 bytes / License: Amazon Ergo Open-Weights License; retrieved December 5, 2026)
    <https://huggingface.co/Amazon-FMR/Ergo>
21. Amazon, "Introducing Amazon Ergo: A fast, cost-effective open-weights model" (December 1, 2026)
    <https://www.aboutamazon.com/amazon-ergo>
22. Artificial Analysis, "Kimi K3.1 Pro," "Amazon Ergo" (Intelligence Index v5.0.2: Kimi K3.1 Pro 47 / Amazon Ergo 38; both Open weights model; accessed December 5, 2026)
    <https://artificialanalysis.ai/models/kimi-k3-1-pro>
    <https://artificialanalysis.ai/models/amazon-ergo>
23. AICoder, "Moonshot Releases Kimi K3.1 Pro Open Weights on Hugging Face" (November 4, 2026; the official account announced the weights at 16:00 UTC on November 4)
    <https://www.aicoder.com/news/news-20261104-kimi-k3-1-pro-open-weights-released-hugging-face-2-8t-mxfp4-license-20m-maas-clause>

(Added on December 27, 2026)<br/>
24. Z.ai, "zai-org/GLM-5.4," official Hugging Face repository (weights released December 23, 2026 / 753,985,860,610 parameters / 282 safetensors files totaling 780,238,652,828 bytes / MXFP8, with a BF16 version of about 1.51TB; retrieved December 28, 2026)
    <https://huggingface.co/zai-org/GLM-5.4>
25. Z.ai, "GLM-5.4: Toward Generalized Coding with Our First Loop Transformer" (November 23, 2026; "reaching intelligence levels comparable to 2T-3T parameter models") *[party-to-the-claim]*
    <https://z.ai/blog/glm-5.4>
26. Mistral AI, "mistralai/NemoChonk-Flash-422B-A24B-Preview," official Hugging Face model card (Mistral 5 Flash Preview / 422.1B total, 24.1B active / Required hardware: 8xH100, 4xH200, 2xB200 or 2xB300 / 13 safetensors files totaling 258,266,030,870 bytes; retrieved December 28, 2026)
    <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview>
27. DeepSeek, "deepseek-ai/DeepSeek-V4.1-Flash-1214," official Hugging Face repository (released December 14, 2026 / 48 safetensors files totaling 510,296,712,944 bytes / MIT License; retrieved December 28, 2026)
    <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>
28. vLLM Project, official recipes (vram_minimum_gb: Kimi K3.1 Pro 1,874 / Amazon Ergo 980 / GLM-5.4 936 / DeepSeek V4.1 Flash 1214 614 / Mistral 5 Flash 310; retrieved December 28, 2026)
    <https://github.com/vllm-project/vllm/tree/main/recipes/models>
29. Artificial Analysis, "Comparison of Open Source Models" (Intelligence Index v5.1.1; accessed December 28, 2026)
    <https://artificialanalysis.ai/models/open-source>

*The weight-size figures—approximately 5.6 TB in BF16, 2.8 TB in INT8, and 1.4 TB in INT4—are arithmetic estimates based on Moonshot’s reported total of 2.8 trillion parameters, not figures officially disclosed by Moonshot. The actual distribution format on July 27, 2026 was MXFP4, with a reported file size of 1.56 TB (PC Watch, July 28, 2026).*

<br/>

---

# Chapter 4: Release Without a License

As of July 18, 2026, one thing about Kimi K3 could not be confirmed:<br/>
**the conditions under which it could be used.**

## In Independent Evaluators’ Registries, It Was Proprietary

Vals AI’s Kimi K3 page stated:<br/>
**License type: Proprietary (contact us to get access).**

Artificial Analysis displayed: **weights not publicly available**.

Two days after its announcement, the world’s largest open-weight model<br/>
was still listed as proprietary in independent evaluators’ databases.<br/>
This is not irony. It is **an accurate third-party record of the observed distribution state**.

The hierarchy of independence must be made explicit.<br/>
Moonshot’s announcement expressed an **intention** to make the model open.<br/>
Vals AI and Artificial Analysis recorded the **state** that the model had not yet been distributed.<br/>
**State is stronger than intention.**

## There Is Precedent, but No Text

In the research for this book, **I could not locate the complete formal license for K3.**<br/>
The redistribution conditions, whether military use was restricted, and whether modified versions had to be disclosed all remained unconfirmed.

The only text I found belonged to the previous generation.<br/>
The Kimi K2 family uses a **Modified MIT** license.<br/>
For commercial services with more than **100 million monthly active users or more than $20 million in monthly revenue**,<br/>
the license triggers an obligation to display “Kimi K2 / K2.5” in the user interface.

Some specialist media reported that K3 would use the same Modified MIT license.<br/>
But that is an inference from precedent, not confirmation from the text.<br/>
**The fact that K2 used Modified MIT does not guarantee that K3 does.**

Why does this matter?<br/>
Because licensing directly determines how much power an open-weight model has to disrupt an industry.<br/>
Is commercial use unrestricted? Is redistribution unrestricted? Is military use restricted? Must modifications be published?<br/>
**Depending on the combination of those four conditions, the same weights become a completely different strategic asset.**

## “Open Weight” Is Not “Open Source”

We must settle the definitions.

**Open source** means the blueprint of software is released so that anyone can reproduce, modify, and redistribute it.<br/>
**Open weight** means that **only the files containing trained parameters** are released.

Kimi K3 was scheduled to release the latter.<br/>
The training pipeline would not be released.<br/>
The complete source code for the architecture would not be released.<br/>
**The training data itself would not be released.**

There is no established academic or technical consensus that this qualifies as “open source.”<br/>
Threshold clauses such as those in Modified MIT—100 million MAU or $20 million in monthly revenue—also depart from<br/>
the Open Source Initiative’s definition, which requires unconditional redistribution and commercial use.

Meta has a similar structure.<br/>
The Llama 4 Community License contains a ceiling of **700 million MAU**.<br/>
The genuinely permissive case is OpenAI’s gpt-oss-120b under Apache 2.0.<br/>
**And gpt-oss-120b has an Intelligence Index of 24.**

**Permissiveness and capability are now inversely correlated.**<br/>
The model with the most open license is furthest from the frontier.<br/>
The open-weight model closest to the frontier had not even disclosed its license.

```mermaid
graph LR
    A["Four layers of 'open'<br/>──────<br/>How much is actually open?"] --> B["1. Weights<br/>──────<br/>K3: scheduled for 7/27<br/>Not yet distributed"]
    A --> C["2. Training data<br/>──────<br/>Closed"]
    A --> D["3. Training code<br/>──────<br/>Closed"]
    A --> E["4. License text<br/>──────<br/>Unconfirmed<br/>K2 family: Modified MIT"]
    B --> F{"Can something that cannot be reproduced<br/>be called verified?<br/>──────<br/>The institutional wall"}
    C --> F
    D --> F
    E --> F
    F --> G["Inverse correlation between permissiveness and capability<br/>──────<br/>gpt-oss-120b: Apache 2.0 / Index 24<br/>Llama 4: 700M MAU ceiling / Index 14<br/>Kimi K3: text unconfirmed / Index 57"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style D fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

*In the diagram above, "release planned (7/27)" and "license text unverified" reflect the state as of July 18, 2026. Both were resolved on July 27. See the addendum at the end of this chapter.*

## Within Six Days, the Factual Foundation Will Be Rewritten

From July 18, 2026—the date this book was written—three events were scheduled within a span of only six days.

* **July 27**: Moonshot’s promised release date for the full weights. Only then would independent third-party verification become possible
* **August 1**: The 60-day deadline under U.S. Executive Order 14409, when agencies including the NSA were to define criteria for “covered frontier models”
* **August 2**: Enforcement authority for the EU AI Act’s GPAI obligations was to take effect

This book was therefore written **immediately before the structure became fixed**.<br/>
That is not a weakness.<br/>
There is value in stating now what will and will not become settled six days later.<br/>
Written after the fact, it becomes commentary. Written before the fact, it becomes a testable prediction.

The prediction of this book is:<br/>
**Even if the weights are released on July 27, Privileged Open will not disappear.**<br/>
The 64-accelerator requirement will remain. The 1.4–5.6 TB mass will remain.<br/>
And if the license contains threshold clauses, the largest commercial uses will carry the most conditions.<br/>
**What disappears is unverifiability—not inaccessibility.**

## No One Locked the Door. Yet No One Can Enter

The wall of physics (Chapter 3) and the wall of institutions (this chapter) express the same point from different angles.

**Openness is not a declaration or an intention. It is a state.**<br/>
And openness as a state requires not only distributed weights,<br/>
but also the resources to execute them, the conditions under which they may be used, and the materials required to reproduce them.<br/>
At that moment, Kimi K3 possessed none of the four. **They were only promised.**

The next chapter changes perspective.<br/>
Suppose everything is provided: the weights are distributed, the conditions are clear, and someone can run the model.<br/>
Then **what do AI labs sell in order to survive?**

## Addendum (July 28, 2026): The Text Existed

This chapter is titled "Release Without a License."<br/>
As of July 18, 2026, K3's formal license text could not be found.<br/>
On July 27, the text was published. **The title of this chapter no longer holds.**

### What held, 1: The threshold clauses were there

This chapter predicted that "if the license contains threshold clauses, the larger the commercial use, the more conditions attach."<br/>
The published text contains two thresholds.

* For businesses offering the model as **Model as a Service**, where total revenue including affiliates exceeds **$20 million** over twelve consecutive months, a separate agreement with Moonshot AI is required before commercial use
* For commercial products or services exceeding **100 million** monthly active users, or **$20 million** in monthly revenue, the UI must display "Kimi K3" prominently

**These are the same levels as the K2 family (100M MAU / $20M monthly revenue).**<br/>
The text was new; the thresholds did not move.

### What held, 2: It was not Modified MIT

This chapter wrote: "Some specialist outlets report that K3 carries the same Modified MIT license. But that is an inference from precedent, not a verification of the text."

The name of the published license is **Kimi K3 License**.<br/>
The official Hugging Face model card states that both the code repository and the model weights are released under it.<br/>
**It is not Modified MIT.**<br/>
The construction resembles MIT, but the name and the conditions are different.

The inference from precedent did not hold.<br/>
**This chapter's decision to write "the precedent exists, but the text does not" and refuse the inference proved correct.**

### What remained

This chapter argued that openness is not a declaration or an intention but a state,<br/>
and that openness as a state requires four things: distributed weights, the resources to execute them,<br/>
the conditions under which they may be used, and the materials required to reproduce them.

On July 27, **two** of the four arrived.<br/>
The weights were distributed. The conditions were stated.<br/>
But **the resources required remain 64 accelerators**,<br/>
and **the training data and training code are still not public.**

No one has locked the door. The conditions are posted on it.<br/>
Even so, those who can enter remain few.


## Addendum 2 (August 17, 2026): Binding by Time, Without Issuing a Text

This chapter was titled "Release Without a License."<br/>
On July 27, Kimi K3's license text was published, and the title no longer held.<br/>
Three weeks later, **a case emerged in which the title holds again—in a different sense.**

### What Was Released Was Not a Model but a Schedule

On August 14, 2026, Z.ai announced GLM-5.3.<br/>
From that day it was available to every GLM Coding Plan user.<br/>
But **the weights have not been published, and no license text exists.**

What Z.ai names as the condition for release is neither a text nor a date.<br/>
It is **the completion of safety evaluation and hardening.**

The previous generation, GLM-5.2, was published under the MIT License, with no threshold clauses.<br/>
But **Z.ai has never stated that GLM-5.3 will carry the same license.**<br/>
A sentence this chapter wrote in July applies again, unchanged:<br/>
**there is precedent, but there is no text.**

### The Reason Changed

Kimi K3's period of non-release lasted ten days. No reason was given.<br/>
GLM-5.3 is different. Z.ai has stated its reason explicitly.

The official documentation records that GLM-5.3 scores 84.5% on CyberGym<br/>
and that its ExploitBench score more than doubled, from 24.4% to 54.4%.<br/>
The company has stated that it chose a staged release because of **dual-use risk**.<br/>
Selected security partners evaluate the model first in controlled settings;<br/>
broader API access and the weights follow.

**This is a different form from the textual restriction this chapter examined.**<br/>
Kimi K3 published first, then bound users through its license text.<br/>
GLM-5.3 partitions the release itself by time, before any text is issued.

A threshold clause binds only large commercial users.<br/>
Staging the release date **makes every user wait equally.**

### The Second Form of Privileged Open

This chapter wrote that openness is neither a declaration nor an intention, but a state.<br/>
Four things are required for openness as a state: distributed weights, the resources to run them,<br/>
the conditions under which they may be used, and the materials to reproduce them.

For GLM-5.3, as of August 17, 2026, the number of these that are in place is **zero.**<br/>
The weights are unpublished. The runtime requirements are unknown. The conditions are undisclosed.<br/>
Neither training data nor training code is public.<br/>
What is available is access through a paid plan.

Kimi K3 was in a state of "published, yet unreachable."<br/>
GLM-5.3 is in a state of "announced as forthcoming, but not yet published."<br/>
**The same word denotes two different states.**

And Z.ai's stated reason connects to the argument of Chapter 7.<br/>
Withholding a release on grounds of safety is a form of review.<br/>
What differs is that the party conducting it is not a regulator but **the entity that built the model.**

*As of August 17, 2026, neither a license name nor license text has been published for GLM-5.3. Z.ai's official developer documentation contains no statement regarding the license. Some third-party sites present descriptions that presuppose an MIT License, but each is an inference from precedent within the GLM-5 family rather than a verification of GLM-5.3's text.*

*Regarding the timing of the weight release, descriptions stating "approximately two weeks after launch" circulate across multiple outlets and are attributed to the text of Z.ai's official blog post. At the time of writing this addendum, the official blog text could not be retrieved directly, and this point is therefore treated as reported information.*

## Addendum 3 (October 18, 2026): The Text Came Out. It Was Not MIT

(Added on October 18, 2026)<br/>
Addendum 2 wrote that "Z.ai has never stated that GLM-5.3 will adopt the same license."<br/>
On August 27–28, 2026, the text came out together with the weights. Its name is the "GLM-5.3 License." **It is not MIT.**<br/>
The "approximately two weeks after launch" that Addendum 2 held as reported information also turned out as reported.

### The Threshold Rose 500-Fold

The GLM-5.3 License permits use, copying, modification, distribution, sublicensing, and sale.<br/>
Exactly one condition is added.<br/>
Anyone operating a "Model as a Service"—providing third parties with access to inference or fine-tuning that gives them meaningful control over inputs, parameters, or training data—<br/>
**whose aggregate revenue, together with its affiliates, exceeds US$10 billion in any twelve consecutive months must pass Z.AI's security review before commercial use.**<br/>
The scope and method of that review are determined by Z.AI.

The Kimi K3 License required an individual agreement at US$20 million in annual revenue from a Model-as-a-Service business.<br/>
The GLM-5.3 License's threshold is 500 times that.<br/>
There is no MAU clause, and the attribution obligation is limited to the ordinary copyright notice.

**The text binds a narrower set of parties. But the manner of binding has changed.**<br/>
What the Kimi K3 text demanded was a contract.<br/>
What the GLM-5.3 text demands is **a review conducted by the entity that built the model.**

Addendum 2 described the decision to delay release on safety grounds as "review by the party itself."<br/>
That review remained inside the license text after release.<br/>
The wall of time dissolved, and the review moved into the text.

### Of the Four, What Is Now in Place

Four things are required for openness as a state: distributed weights, the resources to run them, the conditions under which they may be used, and the materials to reproduce them.<br/>
What stood at zero on August 17 stands as follows on October 18.

* Distributed weights: **in place** (Hugging Face, 753B, 756 GB)
* Resources to run them: **now measurable.** No official minimum configuration is given
* Conditions of use: **in place** (GLM-5.3 License)
* Materials to reproduce: no release of training data could be confirmed

GLM-5.3 has converged on the same state as Kimi K3: published, with limited reach.<br/>
The second form returned to the first form in two weeks.

### Release Without Restriction Also Exists

In the same period, DeepSeek published V4.1 Flash (September 10) and V4.1-Flash-1017 (October 17) under the MIT License.<br/>
No threshold clause. No review clause.<br/>
The inverse of this chapter's title, "Release Without a License"—**release under a license without restriction**—emerged from the same country within the same two months.

Placing the three side by side:

| | From announcement to confirmed text | Text | Threshold |
|---|---|---|---|
| Kimi K3 | 10 days (with the weights, July 27) | Kimi K3 License | MaaS revenue US$20M / 100M MAU |
| GLM-5.3 | About two weeks (with the weights, August 27–28) | GLM-5.3 License | MaaS aggregate revenue US$10B (security review) |
| DeepSeek V4.1 Flash | 0 days (with the weights, September 10) | MIT | None |

**"Chinese open weights" cannot be described by a single condition.**<br/>
Privileged Open is not an attribute of a country; it is an individual state determined by license text and storage size.<br/>
The sentence this chapter wrote in July holds across all three cases.<br/>
Openness is neither a declaration nor an intention, but a state.

*The text of the GLM-5.3 License was verified from the LICENSE file (4.26 kB) in the Hugging Face repository. This addendum's summary is limited to the revenue threshold (US$10 billion, twelve consecutive months), the party conducting the security review (Z.AI), and the definition of Model as a Service (which excludes embedded end-user features and simple request relaying). Conditions on redistribution and whether the text must be inherited by derivative models were not examined in this addendum.*

## Addendum 4 (October 19, 2026): A U.S. License Drew the Same Line as Kimi K3

(Added on October 19, 2026)<br/>
This chapter cited the 700 million MAU ceiling in Meta's Llama 4 Community License as an example of openness with a threshold.<br/>
On October 15, 2026, Meta released Muse Spark Open together with a new license text, the "Muse Model License."<br/>
**The MAU clause is gone. What replaced it is a revenue line.**

### The Line Sits in the Same Place as Kimi K3's

Section 3 of the license provides as follows.<br/>
If the licensee or any of its affiliates runs a business that provides third parties with access to AI models via an API or similar interface, where the third party receives the models' outputs—"Model as a Service"—<br/>
**and the aggregate gross revenue of the licensee and its affiliates exceeds US$20 million during any consecutive twelve-month period,** the licensee must notify Meta and enter into a separate written agreement before offering Muse Spark Open in that business.<br/>
The section does not apply to internal use, research, commercial activity that is not Model as a Service, or use as a component powering features of the licensee's own product.

The Kimi K3 License, recorded in Addendum 1 to this chapter, required a separate agreement with Moonshot AI for businesses offering the model as Model as a Service whose total revenue including affiliates exceeds $20 million over twelve consecutive months.<br/>
**The amount, the period, and the business form covered are the same.**<br/>
Measured against the GLM-5.3 License threshold (US$10 billion), it is one five-hundredth.

This chapter has followed threshold clauses through the license texts of Chinese open weights.<br/>
The license of the most capable U.S. open-weight model has drawn the same line as one of them.<br/>
Addendum 3 wrote that "Privileged Open is not an attribute of a country; it is an individual state determined by license text and storage size."<br/>
**That sentence has held for a U.S. license as well.**

### Attribution and Derivatives Reach Further

The threshold sits in the same place, but the conditions reach further.

* **Attribution:** Any product or service that uses Muse Spark Open or its derivatives must prominently display "Built with Muse Spark Open" in its user interface, documentation, website, or settings menu. There is no scale threshold. The Kimi K3 License's attribution obligation applied only to products with more than 100 million MAU or more than $20 million in monthly revenue
* **Derivatives:** The license defines "Derivatives" as any AI model created, trained, modified (including fine-tuned), **distilled**, or otherwise improved using the Software **or any outputs or results thereof.** Meta claims no ownership of outputs, but a model built from them falls inside the license as a derivative
* **Usage policy:** The Usage Policy (Exhibit A) is incorporated into the license, and compliance with it is a condition

Distillation, which Chapter 6 discussed, appears here not as an accusation but as a defined term in a license.

### The Inverse Correlation Now Holds Only at the Top

This chapter's diagram showed that "permissiveness and capability are inversely correlated." Its values were all July 2026 values on v4.1.<br/>
Placed again on the current ruler (v4.3.2):

| | License | Threshold / conditions | Intelligence Index (v4.3.2) |
|---|---|---|---|
| gpt-oss-120b | Apache 2.0 | None | 12 |
| DeepSeek V4.1 Flash | MIT | None | 39 |
| Muse Spark Open | Muse Model License | MaaS revenue $20M (12 months) / attribution / usage policy | 39 |
| Kimi K3 | Kimi K3 License | MaaS revenue $20M (12 months) / attribution at 100M MAU or $20M monthly revenue | 44 |
| GLM-5.3 | GLM-5.3 License | MaaS aggregate revenue $10B (security review) | 45 |

The top two, 44 and 45, both carry threshold clauses.<br/>
But at 39, an MIT license and a threshold license now sit tied.<br/>
**The inverse correlation between permissiveness and capability now holds only at the top.**

### Of the Four, What Is Now in Place

* Distributed weights: **in place** (Hugging Face, about 1.64 TB in BF16)
* Resources to run them: **stated by the party itself** (two desktop machines; precision not stated; Addendum 4 to Chapter 3)
* Conditions of use: **in place** (Muse Model License)
* Materials to reproduce: not examined in this addendum

*A secondary commentary (Interconnects, October 17, 2026) described this threshold as "more than $20M per month across their entire business." The license text reads "exceeds twenty (20) million US dollars ... during any consecutive twelve (12) month period," and covers only Model as a Service businesses. Reading the period differently produces a twelvefold difference. This addendum uses the wording of the license text.

## Addendum 5 (December 5, 2026): A Third License Joins the Line, and the Time Barrier Returns

(Added on December 5, 2026)<br/>
Addendum 4 wrote that the Muse Model License drew a line at the same amount and over the same period as the Kimi K3 License.<br/>
A third license has now joined that line. And the time barrier, which disappeared once in Addendum 3, has returned at two labs.

### The Kimi K3.1-Pro License: Word for Word the Same

The license for Kimi K3.1 Pro is named the "Kimi K3.1-Pro License."<br/>
Comparing the two LICENSE files on Hugging Face, **the text is word for word identical to the Kimi K3 License**, except for the model name.<br/>
The $20 million total-revenue threshold for Model as a Service (twelve consecutive months) and the attribution requirement at 100 million monthly active users or $20 million in monthly revenue remain unchanged.<br/>
Section 4 of both licenses exempts internal use and **use accessed through Moonshot AI's official products or certified inference partners** from both conditions.

### The Amazon Ergo Open-Weights License: A Third License on the Same Line

Section 3 of the Amazon Ergo license provides as follows.<br/>
If the licensee or any of its affiliates operates a Model as a Service business, and **the aggregate gross revenue of the licensee and its affiliates exceeds $20 million during any consecutive twelve-month period**, the licensee must enter into a separate written agreement with Amazon before offering Ergo in that business.<br/>
The section does not apply to internal use, research, commercial activity that is not part of a Model as a Service business, or use of the model to power features of the licensee's own product.

**The amount, the period, and the type of business covered are the same as for Kimi K3 and Muse Spark Open.**<br/>
One Chinese company and two U.S. companies have drawn the same line.

There are also differences:

* **Attribution**: within the text this addendum read, there is no requirement to display the model name
* **Prohibition**: Section 4 prohibits attempts to use Ergo to reverse engineer or reconstruct its training data
* **Acceptable use**: compliance with the Acceptable Use Policy (Exhibit A, dated December 1, 2026) is a condition

### The Time Barrier Has Returned

Addendum 3 recorded that GLM-5.3 released its weights in about two weeks, and that "the second form reverted to the first form in two weeks."<br/>
Since then, two labs have launched flagship models without releasing their weights.

* **GLM-5.4** (Z.ai; November 23, 2026): the official blog says, "We plan to open-source the model weights responsibly after completing necessary safety hardening." No date and no license are given. Artificial Analysis lists it as a **Proprietary model** at 42
* **MiniMax M4** (MiniMax; December 3, 2026): MiniMax calls it an open-weight flagship, but according to reporting, the weights will follow internal and third-party safety evaluations, and its GitHub repository contains neither weights nor a license. Artificial Analysis lists it as a **Proprietary model** at 47

MiniMax M4's 47 ties Kimi K3.1 Pro's 47, the top open-weight score.<br/>
But only one of the two can be downloaded today.<br/>
**At the same score, one is recorded as "open" and the other as "proprietary."**

Addendum 2 wrote of GLM-5.3 that "what was released was not a model but a schedule."<br/>
What GLM-5.4 and MiniMax M4 released is also a schedule. This time, the schedule has no date.

### The Inverse Correlation Still Holds Only at the Top

Here is Addendum 4's table again, on the current ruler (v5.0.2).

| | License | Thresholds / conditions | Intelligence Index (v5.0.2) |
|---|---|---|---|
| gpt-oss-120b | Apache 2.0 | None | 4 |
| Muse Spark Open | Muse Model License | MaaS total revenue $20M (12 months) / attribution / usage policy | 25 |
| DeepSeek V4.1 Flash 1017 | MIT | None | 32 |
| GLM-5.3 | GLM-5.3 License | MaaS combined revenue $10B (security review) | 32 |
| Amazon Ergo | Amazon Ergo Open-Weights License | MaaS total revenue $20M (12 months) / acceptable use policy | 38 |
| Kimi K3.1 Pro | Kimi K3.1-Pro License | MaaS total revenue $20M (12 months) / attribution at 100M MAU or $20M monthly revenue | 47 |

The top two, 47 and 38, both carry licenses that draw the $20 million line.<br/>
At 32, MIT and a threshold license are tied again.<br/>
**Addendum 4's conclusion did not move when the ruler changed.**

### Of the Four, What Is Now in Place

For Kimi K3.1 Pro and Amazon Ergo, here are this chapter's four conditions:

* Distribution of weights: **in place** (Kimi K3.1 Pro about 1.56TB / Amazon Ergo about 626GB; Addendum 5 to Chapter 3)
* Resources to run them: official requirements not confirmed in this addendum
* Conditions of use: **in place** (both license texts confirmed)
* Materials to reproduce: not examined in this addendum

GLM-5.4 and MiniMax M4 have none of the four in place yet.

*The comparison between the Kimi K3 License and the Kimi K3.1-Pro License was made on the LICENSE files in each Hugging Face repository (retrieved December 5, 2026), after normalizing whitespace and replacing the model names with the same string. The Amazon Ergo Open-Weights License was confirmed from LICENSE.md (6,391 characters) in the Amazon-FMR/Ergo repository on Hugging Face. The license defines "Amazon" as Amazon Media EU S.à r.l. for licensees in the EEA, Switzerland, or the United Kingdom, and Amazon.com Services LLC elsewhere. The statements about MiniMax M4's weights are based on multiple reports (December 3–4, 2026); this addendum did not directly confirm MiniMax's primary sources.*

## Addendum 6 (December 27, 2026): Four Hours After the First Commit, a Number in the License Fell to One-Tenth

(Added on December 27, 2026)<br/>
Addendum 5 wrote that GLM-5.4 and MiniMax M4 had released neither weights nor a license.<br/>
One of the two has now kept its promise.

### The GLM-5.4 License: $10 Billion Became $1 Billion

On December 23, 2026, Z.ai released the GLM-5.4 weights on Hugging Face, 30 days after announcing the model.<br/>
The license is named the "GLM-5.4 License." A company that operates a Model as a Service business and whose total revenue, including affiliates, exceeds a set amount over twelve consecutive months must pass Z.AI's security review before any commercial use.<br/>
The mechanism is the same as in the GLM-5.3 License. What differs is the amount.

The repository's history holds two versions of the text.

| Time (December 23, 2026, UTC) | Threshold in the license |
|---|---|
| 11:21 (initial commit) | $10 billion |
| 15:32 (license updated) | **$1 billion** |

The first version carried the same $10 billion as the GLM-5.3 License.<br/>
**About four hours later, it was rewritten to one-tenth of that.**<br/>
This book found no explanation of the reason. Whether an error was corrected or the terms were changed is unknown.

This chapter began with Kimi K3, released without a license text.<br/>
GLM-5.4 raises the next problem.<br/>
**Even when a license exists, it can move. What must be checked is not only whether there is a license, but which day's license it is.**

### Mistral 5: A License That Does Not Ask How Much You Earn

The license for Mistral 5 Flash, released on December 17, is the "Mistral 5 Ecosystem Open-Weight License." It describes itself as a modified version of the MIT license.<br/>
Section 2 requires a separate commercial license with Mistral from any company to which either of these applies:

* It operates a Model as a Service business (**regardless of revenue**)
* Its total revenue, including affiliates, exceeds $1 billion over twelve consecutive months (**regardless of purpose**)

There are only two exceptions: temporary internal use for evaluation, and use through Mistral's official products.<br/>
The Kimi K3 License exempted internal use from its conditions. Under the Mistral 5 license, a company with more than $1 billion in revenue needs an agreement even to use the model internally.

Europe has joined China and the United States in drawing the line.<br/>
**Release with thresholds is no longer the practice of any particular country.**

### The Inverse Correlation Between Permissiveness and Capability Now Holds Only for the Leader

| | License | When a separate agreement or review is required | Intelligence Index (v5.1.1) |
|---|---|---|---|
| Kimi K3.1 Pro | Kimi K3.1-Pro License | MaaS with total revenue above $20M | 43 |
| **DeepSeek V4.1 Flash 1214** | **MIT** | **Never** | **40** |
| GLM-5.4 | GLM-5.4 License | MaaS with total revenue above $1B (security review) | 37 |
| Mistral 5 Flash | Mistral 5 Ecosystem Open-Weight License | All MaaS / any purpose with total revenue above $1B | 37 |
| Amazon Ergo | Amazon Ergo Open-Weights License | MaaS with total revenue above $20M | 35 |

*All revenue figures include affiliates and cover twelve consecutive months. MaaS stands for Model as a Service.*

In Addendum 5, the top two both drew the $20 million line.<br/>
This time, second place went to a model under MIT, with no conditions. It scores higher than three models that carry conditions.<br/>
**"The more capable the model, the stricter the terms" now holds for only one model, the leader.**<br/>
And its margin is just 3 points.

### The Time Barrier: One Dissolved, One Added

| | Announced | Weights released | Days taken |
|---|---|---|---|
| Kimi K3 | July 17 | July 27 | 10 days |
| GLM-5.3 | August 14 | August 27 | 13 days |
| Kimi K3.1 Pro | October 23 | November 4 | 12 days |
| GLM-5.4 | November 23 | December 23 | **30 days** |
| MiniMax M4 | December 3 | Not released | 24 days and counting |
| Kimi K3.2 Flash | December 22 | Not released | 5 days and counting |

MiniMax M4's GitHub page still says, "We will release the weights soon." There is no public repository on Hugging Face.<br/>
For Kimi K3.2 Flash, announced on December 22, Moonshot writes that it will open the weights "in the coming weeks." There is no date and no license.

Artificial Analysis displays Kimi K3.2 Flash at 44 and MiniMax M4 at 43.<br/>
The top open-weight model that can be downloaded today is at 43.<br/>
**Two models that match or exceed the leader have been promised as open, and still cannot be obtained.**

### Of the Four, What Is Now in Place

For GLM-5.4 and Mistral 5 Flash, here are this chapter's four conditions:

* Distribution of weights: **in place** (GLM-5.4 about 780GB / Mistral 5 Flash about 258GB)
* Resources to run them: for Mistral 5 Flash, **stated by the developer** (eight H100s). For GLM-5.4, no memory requirement stated by the developer could be confirmed
* Conditions of use: **in place** (both license texts confirmed)
* Materials to reproduce: not examined in this addendum

MiniMax M4 and Kimi K3.2 Flash still have none of the four in place.

*The two versions of the GLM-5.4 License were confirmed by comparing the LICENSE files in the Hugging Face commit history (cd20088 and e123c58). The only difference was the threshold amount, in English and in Chinese. The time of the initial commit is not necessarily the time the repository became publicly visible. For GLM-5.3, the weight release is counted from the earlier of the dates recorded in Addendum 3 (August 27–28). Elapsed days are as of December 27.*

### References

1. Vals AI, “Kimi K3” (**License type: Proprietary — contact us to get access**)
   <https://www.vals.ai/models/kimi_kimi-k3>
2. Artificial Analysis, “Kimi K3” (**weights not publicly available**)
   <https://artificialanalysis.ai/models/kimi-k3>
3. Moonshot AI, “Kimi-K2 LICENSE” (Modified MIT / attribution obligation above 100M MAU or $20M monthly revenue)
   <https://github.com/moonshotai/Kimi-K2/blob/main/LICENSE>
4. OpenAI, “Introducing gpt-oss” (Apache 2.0)
   <https://openai.com/index/introducing-gpt-oss/>
5. Artificial Analysis, “Llama 4 Maverick” (Llama 4 Community License / Index 14)
   <https://artificialanalysis.ai/models/llama-4-maverick>
6. The White House, “Promoting Advanced Artificial Intelligence Innovation and Security” (June 2, 2026; criteria to be developed within 60 days, around August 1, 2026)
   <https://www.whitehouse.gov/presidential-actions/2026/06/promoting-advanced-artificial-intelligence-innovation-and-security/>
7. European Commission, “Guidelines for providers of general-purpose AI models” (GPAI obligations applied from August 2, 2025; **enforcement authority takes effect August 2, 2026**)
   <https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers>
8. Moonshot AI, “moonshotai/Kimi-K3,” official Hugging Face model card (**Both the code repository and the model weights are released under the Kimi K3 License**)
   <https://huggingface.co/moonshotai/Kimi-K3>
9. Katsumi Takemoto, “Kimi K3 open-weight release rivals Fable 5: 1.56 TB in MXFP4 format,” PC Watch (July 28, 2026; Kimi K3 License rather than Modified MIT / separate agreement required for Model as a Service businesses exceeding $20M over twelve consecutive months / UI attribution required above 100M MAU or $20M monthly revenue)
   <https://pc.watch.impress.co.jp/docs/news/2128308.html>
10. Z.AI DEVELOPER DOCUMENT, "GLM-5.3 - Overview" (API "coming soon" / CyberGym 84.5% / ExploitBench 24.4% to 54.4% / no statement regarding license)
   <https://docs.z.ai/guides/llm/glm-5.3>
11. Z.ai, "GLM-5.2," official Hugging Face model card (MIT License / no threshold clauses)
   <https://huggingface.co/zai-org/GLM-5.2>
12. Nathan Lambert (Interconnects), "GLM-5.3: How Chinese labs keep stride with the frontier" (August 14, 2026; quotes Z.ai's statement on the staged release)
   <https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride>

(Added on October 18, 2026)<br/>
13. Z.ai, "GLM-5.3 License" (LICENSE file in Hugging Face zai-org/GLM-5.3 / Model-as-a-Service operators whose aggregate revenue with affiliates exceeds US$10 billion in any twelve consecutive months must pass Z.AI's security review before commercial use / scope and method of review determined by Z.AI / no MAU clause)
   <https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE>
14. DeepSeek, "deepseek-ai/DeepSeek-V4.1-Flash," official Hugging Face model card (**This repository and the model weights are licensed under the MIT License** / initial commit September 10, 2026)
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>
15. DeepSeek, "deepseek-ai/DeepSeek-V4.1-Flash-1017," official Hugging Face model card (MIT License / initial commit October 17, 2026)
   <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>
16. Artificial Analysis, "GLM-5.3" (**Open weights model** / License: GLM-5.3 License / 753B total, 40B active; accessed October 18, 2026)
   <https://artificialanalysis.ai/models/glm-5-3>

(Added on October 19, 2026)<br/>
17. Meta, "Muse Model License" (LICENSE.md in Hugging Face meta-models/Muse-Spark-Open-816B-A42B; October 15, 2026 / Section 2: obligation to display "Built with Muse Spark Open" / Section 3: notice to Meta and a separate written agreement for Model as a Service where aggregate gross revenue of the licensee and affiliates exceeds $20M over any consecutive twelve months / definition of Derivatives includes training and distillation using outputs / Usage Policy (Exhibit A) / no MAU clause)
   <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B/blob/main/LICENSE.md>
18. Artificial Analysis, "Muse Spark Open," "gpt-oss-120b" (License: Muse Model License / Intelligence Index v4.3.2: Muse Spark Open (Xhigh) 39, gpt-oss-120b (High) 12; accessed October 19, 2026)
   <https://artificialanalysis.ai/models/muse-spark-open>
   <https://artificialanalysis.ai/models/gpt-oss-120b>
19. Nathan Lambert (Interconnects), "Meta shakes up the frontiers, open and closed" (October 17, 2026; describes the threshold as "more than $20M per month across their entire business")
   <https://www.interconnects.ai/p/meta-shakes-up-the-frontiers-open>

(Added on December 5, 2026)<br/>
20. Moonshot AI, "Kimi K3.1-Pro License" (LICENSE in moonshotai/Kimi-K3.1-Pro on Hugging Face; 3,069 characters / identical to the Kimi K3 License except for the model name / Section 4 exempts internal use and use through Moonshot's official products or certified inference partners)
    <https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE>
21. Amazon, "Amazon Ergo Open-Weights License" (LICENSE.md in Amazon-FMR/Ergo on Hugging Face / Section 3: separate written agreement with Amazon if a Model as a Service business's aggregate gross revenue, including affiliates, exceeds $20M in any consecutive 12 months / Section 4: no reverse engineering or reconstruction of training data / Acceptable Use Policy (Exhibit A, dated December 1, 2026))
    <https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md>
22. Z.ai, "GLM-5.4: Toward Generalized Coding with Our First Loop Transformer" (November 23, 2026; "We plan to open-source the model weights responsibly after completing necessary safety hardening" / API (Coming Soon))
    <https://z.ai/blog/glm-5.4>
23. Artificial Analysis, "GLM-5.4," "MiniMax-M4" (both Proprietary model, released December 2026 / Intelligence Index v5.0.2: GLM-5.4 42 / MiniMax-M4 47; accessed December 5, 2026)
    <https://artificialanalysis.ai/models/glm-5-4>
    <https://artificialanalysis.ai/models/minimax-m4>
24. VibeLeaderboard, "MiniMax launches 2.74T-parameter M4 model, open weights still pending" (December 3, 2026; "open weights to follow," no date)
    <https://www.vibeleaderboard.ai/articles/minimax-m4-release-20261203>
25. Digital Applied, "MiniMax M4: Price, Benchmarks, Access and Open Weights" (as of December 4, 2026, no weights and no license file in the repository)
    <https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights>

(Added on December 27, 2026)<br/>
26. Z.ai, "GLM-5.4 License" (LICENSE in zai-org/GLM-5.4 on Hugging Face / initial commit (cd20088) $10 billion, updated version (e123c58) $1 billion / for Model as a Service businesses whose total revenue including affiliates exceeds the threshold over twelve consecutive months, Z.AI's security review before commercial use; retrieved December 28, 2026)
    <https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE>
    <https://huggingface.co/zai-org/GLM-5.4/commits/main>
27. Mistral AI, "Mistral 5 Ecosystem Open-Weight License" (LICENSE.md in mistralai/NemoChonk-Flash-422B-A24B-Preview on Hugging Face / Section 2: separate commercial license for Model as a Service operators, or for companies whose total revenue including affiliates exceeds $1 billion over twelve consecutive months / Section 3: exempts temporary internal use for evaluation and use through official products; retrieved December 28, 2026)
    <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md>
28. MiniMax, "MiniMax-M4," GitHub ("We will release the weights soon." / last updated December 4, 2026; retrieved December 28, 2026)
    <https://github.com/MiniMax-AI/MiniMax-M4>
29. Moonshot AI, "Kimi K3.2 Flash Tech Blog" ("We'll roll out API access and open the model weights in the coming weeks.")
    <https://www.kimi.com/en/blog/kimi-k3-2-flash>
30. Artificial Analysis, "Kimi K3.2 Flash," "MiniMax-M4" (both Proprietary model / Intelligence Index v5.1.1: Kimi K3.2 Flash 44 / MiniMax-M4 43; accessed December 28, 2026)
    <https://artificialanalysis.ai/models/kimi-k3-2-flash>
    <https://artificialanalysis.ai/models/minimax-m4>

*As of the research cutoff for this book (July 18, 2026), K3’s formal license text, redistribution conditions, military-use restrictions, and disclosure obligations for modified versions could not be confirmed. Reports describing the license as Modified MIT existed, but the only text verified was that of the K2 family.*

<br/>

---
# Chapter 5: The Day Intelligence Stopped Being the Product

The performance premium collapsed.<br/>
Open weights came within a few months of the frontier.<br/>
According to Epoch AI, inference prices are falling at a pace of **9-fold to 900-fold per year, with a median annual decline of 50-fold**.

So are proprietary AI labs finished?

**The data does not support that conclusion.**

## $47 Billion Is Not Payment for Intelligence

Anthropic’s official disclosures, arranged chronologically, tell the story.

* **February 12, 2026**: Raised $30 billion in a Series G at a post-money valuation of $380 billion. **Run-rate revenue: $14 billion.** The company explicitly identified “enterprises and developers” as the main growth drivers
* **The same day**: **Claude Code alone reached a $2.5 billion run rate**, with **more than half coming from enterprise customers**
* **April 16, 2026**: Revenue rose from approximately $9 billion at the end of 2025 to **more than $30 billion**. The number of customers spending more than $1 million annually increased from over 500 to **more than 1,000**
* **May 28, 2026**: Raised $65 billion in a Series H at a post-money valuation of $965 billion. **Run-rate revenue surpassed $47 billion**

OpenAI disclosed a similar structure on March 31, 2026.<br/>
**Monthly revenue of $2 billion. Nine hundred million weekly active users. More than 50 million subscribers.<br/>
And enterprise revenue exceeding 40% of the total.**<br/>
The company officially stated that its enterprise business was expected to match its consumer business by the end of 2026.

All of these are [Interested Party] disclosures.<br/>
They are not audited financial statements verified by an independent third party.<br/>
But at least one conclusion can be drawn securely from these primary sources.

**The center of AI-lab revenue is no longer “access to the smartest model.”**<br/>
Enterprise deployment. Developer workflows. Cloud delivery. Sales and integration support.<br/>
The fact that Claude Code became an independent $2.5-billion revenue pillar, with more than half coming from enterprise contracts,<br/>
shows that **what is being sold is not intelligence itself, but the machinery that embeds intelligence into work**.

## Enterprise Customers Still Choose Closed Models

According to a Menlo Ventures report dated December 9, 2025,<br/>
enterprise LLM spending was divided as follows: **Anthropic 40%, OpenAI 27%, Google 21%, and open-source models 11%**.

Precision matters here.<br/>
**Menlo is a venture-capital firm and therefore a [Stakeholder].**<br/>
A market estimate published by an actor with investments in AI companies must not be treated as independent primary evidence.

Even so, the figure is consistent with the primary disclosures from OpenAI and Anthropic.<br/>
Enterprise revenue is growing, the number of large enterprise customers has doubled, and businesses are paying for Claude Code.<br/>
Against that background, a world in which **89% of enterprise spending flows to closed providers** is internally coherent.

Menlo also addresses why.<br/>
In domains such as IT and data science, **reliability and deep integrations matter more than speed**.

That suggests the basis of the premium may have shifted<br/>
from “it is the smartest” to “it is easier to deploy internally, more dependable, and able to withstand audit.”

## But the “Reliability Premium” Has Never Been Measured

Here the book must stop and draw a line.

**What percentage of a price differential is justified, on average, by “reliability,” “safety certification,” and “integration support”?<br/>
In the research for this book, I found no independent study that directly measured it.**

What exists are market estimates from [Stakeholders] and self-reported claims from [Interested Parties].<br/>
The “reliability premium” is one of the most frequently invoked—and **least measured**—concepts in the industry.

The same is true of causality.<br/>
The fall in inference prices is real (Epoch AI, [Independent Primary]).<br/>
The intensification of competition is also real.<br/>
But **no independent study has isolated the direct effect of Kimi K3 or DeepSeek on OpenAI’s or Anthropic’s pricing**.<br/>
We can say that prices fell and competition intensified.<br/>
We must also say that **the causal decomposition remains unresolved**.

```mermaid
graph LR
    A["Intelligence<br/>──────<br/>Performance premium<br/>Commoditized"] -->|"Value flows out"| B{"Where did it go?"}
    B --> C["Enterprise integration<br/>──────<br/>Anthropic: 1,000+ large customers<br/>OpenAI: enterprise revenue >40%<br/>[Interested Party / strong evidence]"]
    B --> D["Developer workflows<br/>──────<br/>Claude Code: $2.5B<br/>More than half enterprise<br/>[Interested Party / strong evidence]"]
    B --> E["Reliability premium<br/>──────<br/>No independent study measures<br/>how much price difference it justifies<br/>[Unmeasured gap]"]
    B --> F["Consumer platform<br/>──────<br/>OpenAI: 900M weekly users<br/>50M+ subscribers<br/>[Interested Party / strong evidence]"]

    style A fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

The whitest node in the diagram is the one with the weakest empirical foundation.<br/>
**The proposition on which the industry relies most heavily is the one measured least.**

## Open—and Still Sold at a Premium

There is another revealing intersection.

Kimi K3 is sold at $3 for input and $15 for output—**pricing in the Claude Sonnet range**.<br/>
DeepSeek V4 Pro, by contrast, is priced at $0.435 for input and $0.87 for output—**roughly one-seventh to one-seventeenth as much**.<br/>
Both describe themselves as open weight.

In the same week, Anthropic moved its highest-end model to usage-based pricing.<br/>
**Proprietary models are moving away from flat-rate access, while open weights are moving toward paid APIs.**<br/>
The two meet at the point called price.

Europe’s Mistral adopts this structure most explicitly.<br/>
As of April 28, 2026, Mistral Medium 3.5 was officially documented as an **open-weight model under Modified MIT**,<br/>
while the company simultaneously operated proprietary APIs and Le Chat Enterprise.<br/>
**It did not move in one direction from open to closed.<br/>
It was designed from the start to hold both at once.**

That is the structure revealed by K3’s pricing.<br/>
Openness is a means of acquiring **mindshare**; revenue is recovered through the **hosting environment**.<br/>
Distributing weights and charging money are not contradictions.

## No Collapse—but the Product Changes

The conclusion of this chapter can be expressed through two negations.

**“Proprietary will collapse.” The data does not support it.**<br/>
Anthropic’s run rate is $47 billion. It has more than 1,000 customers spending over $1 million annually. OpenAI earns $2 billion per month.<br/>
An estimated 89% of enterprise LLM spending still flows to closed providers (a [Stakeholder] estimate, but one consistent with primary disclosures).

**“Nothing will change.” The data supports that even less.**<br/>
Inference prices are falling at a median rate of 50-fold per year.<br/>
Open weights have come within four months of the frontier.<br/>
And the companies themselves disclose that they are selling integration and reliability, not merely intelligence.

What happens is not collapse.<br/>
**What closed-model companies sell shifts from capability to operational assurance.**

The next chapter enters the largest dispute created by that shift:<br/>
**Was the performance of the Chinese models stolen?**

## Addendum (December 27, 2026): The Toll Gate Was Written into the License

(Added on December 27, 2026)<br/>
This chapter cited Mistral as an example of a design that holds open and closed at the same time from the start.<br/>
Distribute the weights to spread the name, and collect revenue on the company's own hosting. That is the structure.

The license for Mistral 5, released on December 17, 2026, puts that structure into words.<br/>
Section 2 requires a separate commercial license from any business that provides the model to others, regardless of revenue.<br/>
Section 3 exempts use through Mistral's official products from that condition.

In other words, anyone can download the weights. To build a business selling access to them, there is no way but an agreement with Mistral.<br/>
**The weights are given away. The right to sell them is kept.**<br/>
The structure this chapter read from prices has become the language of a license.

*The license as a whole is described in Addendum 6 to Chapter 4. This book has not confirmed any figure showing how much the license has contributed to Mistral's revenue.*

### References

1. Anthropic, “Anthropic raises $30 billion in Series G funding at $380 billion post-money valuation” (February 12, 2026; $14B run rate / Claude Code $2.5B run rate, more than half enterprise / growth led by enterprises and developers)
   <https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation>
2. Anthropic, “Anthropic expands partnership with Google and Broadcom for multiple gigawatts of next-generation compute” (April 16, 2026; approximately $9B at end-2025 → more than $30B / customers spending more than $1M grew from 500+ to 1,000+)
   <https://www.anthropic.com/news/google-broadcom-partnership-compute>
3. Anthropic, “Anthropic raises $65B in Series H funding at $965B post-money valuation” (May 28, 2026; **run rate $47B**)
   <https://www.anthropic.com/news/series-h>
4. OpenAI, “OpenAI raises $122 billion to accelerate the next phase of AI” (March 31, 2026; $2B monthly revenue / 900M weekly users / 50M+ subscribers / **enterprise revenue above 40%** / expected to match consumer business by year-end 2026)
   <https://openai.com/index/accelerating-the-next-phase-ai/>
5. Menlo Ventures, “2025: The State of Generative AI in the Enterprise” (December 9, 2025; Anthropic 40% / OpenAI 27% / Google 21% / **open source 11%** / reliability and deep integrations matter more than speed) *[Stakeholder]*
   <https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/>
6. Epoch AI, “LLM inference prices have fallen rapidly but unequally across tasks” (March 12, 2025; **9×–900× annual declines / median 50× per year** / acceleration since 2024)
   <https://epoch.ai/data-insights/llm-inference-price-trends>
7. Mistral AI, “Mistral Medium 3.5 – Model Card” (April 28, 2026; **Modified MIT open weights**)
   <https://docs.mistral.ai/models/model-cards/mistral-medium-3-5-26-04>
8. Mistral AI, “Medium is the new large.” (parallel operation of proprietary API and Le Chat Enterprise)
   <https://mistral.ai/news/mistral-medium-3/>

(Added on December 27, 2026)<br/>
9. Mistral AI, "Mistral 5 Ecosystem Open-Weight License" (Sections 2 and 3; retrieved December 28, 2026)
   <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md>

*Neither OpenAI nor Anthropic discloses a precise three-way split among API, subscription, and enterprise-contract revenue. No independent study found in this research directly measured what percentage of a price differential is justified by a “reliability premium.”*

<br/>

---

# Chapter 6: Distillation—the Accusation That Has Not Been Proven

Why did Chinese open weights reach the frontier within months?<br/>
One explanation now dominates the debate.

**Because they stole it.**

## 24,000 Accounts and 16 Million Interactions

In 2026, Anthropic made an official accusation.<br/>
It claimed that DeepSeek, Moonshot, and MiniMax used **approximately 24,000 fraudulent accounts**<br/>
to conduct **more than 16 million interactions** and extract—distill—Claude’s reasoning capabilities.

Before that, in January 2025, OpenAI told the *Financial Times* that it had seen evidence that DeepSeek used OpenAI outputs for training.

Anthropic accompanied its claim with technical indicators.<br/>
Access through obfuscated routers. Large-scale extraction of chain-of-thought behavior and logic for bypassing safety filters.<br/>
And similarities in outputs.

The implication is clear.<br/>
**The myth that Chinese companies built frontier-class models for a few million dollars<br/>is actually the result of free-riding on tens of billions of dollars of American R&D.**

## The Accusation Has Not Been Independently Verified

This is where the classification used by this book matters.

Anthropic’s claim is [Interested Party] evidence.<br/>
The figures 24,000 and 16 million were **calculated from Anthropic’s own logs and published by Anthropic itself**.<br/>
In the research for this book, I found no record of third-party verification.

There is something more important still.<br/>
**I also found no formal rebuttal from Moonshot.**<br/>
Three independent research lines reached the same conclusion: no official technical refutation based on data from the Chinese companies was available.

The current state is therefore:

* Accusers: claims exist, limited evidence has been released, [Interested Party]
* Accused parties: **silence**
* Independent verification: **none**

**This is not yet an established incident. It is still a claim.**

## Even Epoch AI Has Not Measured It

There is another decisive gap.

**How much of the performance gain does distillation explain?**<br/>
How much of Chinese models’ capability comes from genuine technical advances—extreme sparsity, Kimi Delta Attention, and other architectural improvements—and how much depends on extraction from American models?

No study has performed this decomposition quantitatively.<br/>
This is not a minor omission.<br/>
Without it, **the premises of the policy debate over whether open weights should be regulated remain suspended in midair**.

The low-cost mythology around the claim that “DeepSeek trained for $5.5 million” has likewise never been independently audited.<br/>
No primary data objectively proves the cost of training from scratch.

## If the Teacher Is Stronger, Does the Student Get Smarter?

The gap left by unmeasured contribution runs deeper still.

**No one has established why distillation works in the first place.**

On July 22, 2026, Nathan Lambert and Florian Brand took up this question directly on Interconnects.<br/>
The trigger was Ben Thompson of Stratechery, author of one of the most widely read blogs in tech, who had made a strong claim about distillation.<br/>
**As reinforcement learning becomes the center of training, he argued, distillation is becoming more impactful, not less.**<br/>
The Chinese labs, he suggested, are using the strongest models—Fable 5, GPT-5.6—as graders during RL.

Lambert rejects this clearly, on technical and specific grounds.

First, **large RL runs involve millions to tens of millions of rollouts.**<br/>
Figures published by Thinking Machines put their final RL run in the range of twenty to forty million.<br/>
Sending that through the Fable 5 or GPT-5.6 API for grading would be prohibitively expensive.<br/>
Those models are also comparatively slow, making them **a time bottleneck**.<br/>
And there is no guarantee they would outperform a purpose-built grader of one's own.

Second, distillation does its work in the **SFT (supervised fine-tuning)** stage.<br/>
Extract reasoning tokens along with tool calls and you have high-quality SFT data.<br/>
It is also why a model may answer "I am Claude"—personality is formed at this stage.<br/>
But **the core of capability is built during RL, and that is where the money and compute go.**

Third—and this is decisive:

**The proposition that the strongest model makes the best teacher has not been established in the literature.**

By Lambert's account, researchers have revisited this question many times,<br/>
and none have found that the top-performing model in a domain is the best teacher for it.<br/>
The state-of-the-art open SFT dataset is in fact **built on QwQ-32B, an older reasoning model.**<br/>
Why generating completions from GLM-5.2 and running SFT on them does not simply improve a model, no one can explain.

Lambert's own words go further.<br/>
Given a magical API that returned reasoning traces from Claude or Gemini on demand,<br/>
he says he **does not know** whether fine-tuning OLMo on them would make OLMo smarter.<br/>
He calls this one of the wildest unanswered research questions in the field.

The weight of that admission deserves precision.<br/>
The speaker is a researcher who specializes in open-model training methods and trains models himself.<br/>
And he is saying that **not only is distillation's contribution unquantified—whether it works at all cannot be asserted.**

Brand folds the argument into a single refutation.<br/>
If Chinese performance were explained by distillation alone,<br/>
**anyone could use the same data to catch up to GLM or Kimi K3.**<br/>
That is not what has happened.

In the previous section, this book noted that no study decomposes distillation's contribution.<br/>
This section adds something more serious.<br/>
**It is not that the contribution has gone unmeasured. There is not yet a theory of what contributes what.**

And on top of that, policy is being built.

## The Position Reversed Within a Year

Now place Dario Amodei’s statements on a timeline.

Amodei has widely been described as consistently warning about the dangers of open-source AI since his July 2023 testimony before the U.S. Senate.<br/>
(However, the research for this book could not verify the verbatim testimony from a primary source.<br/>
Only multiple secondary references were found. **I therefore avoid asserting the exact content.**)

A primary source that can be verified is his 2026 essay, *The Adolescence of Technology*.<br/>
There, Amodei describes chip export controls as a **“great example … [that] mostly just work.”**<br/>
His position is that **regulation works**.

Then, in 2026, Anthropic publicized the distillation attacks and positioned itself in favor of stronger regulation.

## The Critique of Regulatory Capture

This configuration triggered a fierce response from independent researchers.

On July 12, 2026, Nathan Lambert of *Interconnects* argued that<br/>
**banning open models would not create safety; it would only harm the actors operating in good faith**.<br/>
He called the distillation controversy a **fake problem**, whose real identity was **Anthropic-led regulatory capture**.

The skeleton of the critique is as follows.<br/>
Violating an API’s terms of service is a service-level issue.<br/>
Using that violation as grounds to regulate open-weight models as a category<br/>
is merely political activity designed to **eliminate cheaper alternatives and protect the company’s own high-priced API revenue**.

Has that critique been proven?<br/>
**No.**<br/>
It can be confirmed that OpenAI and Anthropic submitted formal comments to the NTIA in March 2024.<br/>
It can also be confirmed that both warned of CBRN and cyber risks from open weights and requested rigorous safety testing.<br/>
But the research found **no primary evidence sufficient to establish competitive exclusion as the motive—such as money flows or internal draft requests**.

```mermaid
graph TD
    A["Distillation dispute<br/>──────<br/>Why did Chinese models catch up within months?"] --> B["Accusers<br/>──────<br/>Anthropic: 24,000 fraudulent accounts<br/>16M+ interactions<br/>OpenAI: DeepSeek used outputs<br/>[Interested Party]"]
    A --> C["Critics<br/>──────<br/>Lambert: fake problem<br/>regulatory capture<br/>[Discourse]"]
    A --> D{"Independent verification<br/>──────<br/>None"}
    B -.->|"No third-party verification<br/>of the full account"| D
    C -.->|"No primary evidence such as<br/>money flows or internal documents"| D
    E["Accused parties<br/>──────<br/>Moonshot · DeepSeek · MiniMax<br/>Official technical rebuttal: not found"] -.-> D
    D --> F["The premise of policy debate<br/>remains suspended<br/>──────<br/>No one has quantified<br/>distillation's contribution"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style C fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style D fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style E fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style F fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## The Decision Not to Pass Judgment

This book does not declare which side is right.<br/>
**There is not enough independent data to justify a verdict.**

This is not performative neutrality.<br/>
It is the opposite: **it is the strongest claim available**.

On one side, a world-leading AI company makes an accusation based on its own logs.<br/>
On the other, independent researchers question the accuser’s incentives.<br/>
And in the center lies **a gap no one has measured**.

Policy is about to be made on top of that gap.<br/>
On August 1, the American framework is scheduled to become concrete.<br/>
**An unproven accusation may become an institutional premise without ever being proven.**

This is the third face of Privileged Open: the **wall of evidence**.

The next chapter examines the institution itself.

## Addendum (September 25, 2026): An Estimate Has Appeared. A Measurement Has Not

(Added on September 25, 2026)<br/>
This chapter noted that Lambert could not quantify the effect of distillation—could not even say with certainty whether it works.<br/>
In September 2026, in a briefing prepared for the U.S. Congress, Lambert put an estimated number on its contribution.<br/>
Even if Anthropic and OpenAI fully prevented distillation, for example with know-your-customer (KYC) tools, the gap between the strongest U.S. models and Chinese open-weight models **would widen by only 1–2 months**.<br/>
He also noted that distillation is most impactful in new domains and does not make it trivial to create a universally strong final model.

This does not overturn this chapter’s conclusion.<br/>
What has been offered is a researcher’s **estimate**, not an independent **measurement** that decomposes the contribution.<br/>
But the shape of the dispute has changed.<br/>
The accusers claim that distillation underpins Chinese performance.<br/>
The researcher who has examined distillation most deeply estimates its contribution at **1–2 months**.<br/>
**The wall of evidence still stands. But a number estimating its height has now been placed before Congress.**

## Addendum 2 (December 5, 2026): More Accusers. Still No Verifiers

(Added on December 5, 2026)<br/>
Addendum 1 recorded that the researcher who has written most deeply on distillation estimated its contribution at one to two months.<br/>
In the same September, two documents were added on the accusing side.

### The Government Named Names

On September 8, 2026, the National Security Agency (NSA), the Cybersecurity and Infrastructure Security Agency (CISA), and the Federal Bureau of Investigation (FBI) issued joint advisory AA26-251A.<br/>
According to several summaries, the advisory names six companies—DeepSeek, Moonshot AI, Alibaba, MiniMax, StepFun, and Z.AI—and asserts that since at least late 2024 they have conducted "industrial-scale" distillation against U.S. frontier models.<br/>
The advisory reportedly also recommends that providers serve degraded responses to suspected accounts without notifying them.

This chapter has classified the accusers as [party-to-the-claim]—the companies making the accusation.<br/>
**The accusers now include not only companies but governments.**

### An Accusation Different from "Distillation" Appeared

On September 10, 2026, Anthropic published its threat intelligence report, "Detecting and countering misuse of AI: September 2026."<br/>
Its distillation chapter lists operations by several Chinese labs. On Moonshot, it states:

* Over a ten-day period, Moonshot relayed **almost 300,000** customer requests to Anthropic, the vast majority of them routed to Opus
* The relaying used a proxy network of **5,380 fraudulent accounts**, most of which appeared to be located in Singapore and Japan
* Distillation attacks attributable to Moonshot between May and July 2026 amounted to **over 23 million** exchanges

The report also alleges that Moonshot forwarded customer requests to Claude instead of processing them with Kimi, and displayed Claude's responses to those customers.<br/>
That is a different accusation from distillation in the narrow sense of collecting outputs to train on.<br/>
**It is the claim that "Kimi's answers were Claude's answers."**

The same report lists over 151 million exchanges by Alibaba from May to July, over 12.1 million by DeepSeek over 14 days in July, and over 3.4 million by Z.ai (Zhipu) over 17 days in June and July.<br/>
Compared with February's accusation (about 24,000 accounts and over 16 million exchanges), the scale rose by an order of magnitude.

### The Denials Came Without Data

According to reporting, Moonshot issued a statement on September 12 calling rumors that employees had been taken away "entirely fabricated" and saying it had reported the matter to public security authorities.<br/>
One analysis points out that this statement did not address Anthropic's claims themselves.<br/>
VOA (December 3, 2026) reports that Moonshot told Chinese media that Kimi K3's improvements came from architecture changes, and denied that they came from distillation.

Here are the four gaps noted at the end of this chapter, checked again:

* (1) A record of third-party verification of the accusations: **not found**
* (2) An official rebuttal based on technical data: denials have been reported, but **no data has been presented**
* (3) A quantitative breakdown of distillation's contribution to performance gains: **not found** (only the estimate in Addendum 1)
* (4) An independent audit of DeepSeek's training cost: not found

On November 20, the House Committee on Homeland Security and the House Select Committee on China issued a joint report recommending civil and criminal penalties for distillation proxy networks.<br/>
The accusation is beginning to enter the language of legislation.

**The accusations have multiplied. The accusers now include governments as well as companies.**<br/>
**But no one has yet crossed the evidentiary wall.**<br/>
This book still does not pass judgment.

*The description of AA26-251A is based on summaries by the Cloud Security Alliance and others. The CISA advisory page could not be retrieved from this book's research environment on December 5, 2026. What the advisory specifically says about Moonshot has not been confirmed against the primary source in this addendum. The figures from Anthropic's report were confirmed in the report's own text. Moonshot's September 12 statement is secondhand information via Chinese media reporting.*

## Addendum 3 (December 27, 2026): For the First Time, the Accusation Has a Procedure

(Added on December 27, 2026)<br/>
Addendum 2 closed by noting that the accusations were beginning to become the language of legislation.<br/>
In a little over a month, that language passed Congress.

The U.S. Senate on December 20, 2026, and the House on December 21 by a vote of 331 to 0, passed the Export Controls Modernization Act of 2026 (S. 6088).<br/>
On December 27, President Trump said he would not sign it but would not stop it from becoming law. According to reporting, it is expected to become law without his signature on January 1, 2027.<br/>
As of this addendum, it is not yet law.

### The Procedure the Bill Sets Out

The bill defines distillation with the term "model extraction attack."<br/>
It means drawing out the capabilities of a closed-source model without authorization and on an industrial scale. Training that follows the terms of service is treated separately, as a legitimate research method.

If the bill becomes law, it proceeds in this order.

| Deadline (from enactment) | What happens |
|---|---|
| Within 90 days | The President determines who has conducted model extraction attacks, and **which models were derived from them** |
| Within 210 days | The findings are reported to Congress |
| Within 210 days | The Commerce Department decides whether to add the entities to its export control list (the Entity List) |
| No deadline given | The Commerce Department compiles an "AI Model Extraction Attackers List" and publishes it on its website |

The public list will carry not only companies but also **the names of models**.

### Can the Evidentiary Wall Be Crossed?

What this chapter has asked throughout is who did the verifying.<br/>
The bill answers half of that question.

**What moves forward.** Before listing anyone, the Commerce Department must notify the party, provide a summary of the evidence, and give it an opportunity to respond.<br/>
Among the accusations this book has recorded, none has had a procedure in which the accused sees the evidence and answers it.

**What does not change.** The one making the determination is the U.S. government. It already named six companies in September.<br/>
Those it must consult include the owners of the models that claim to have been harmed. Confidential information they submit cannot be disclosed without their permission.<br/>
**The side that made the accusation also makes the ruling. This is a procedure, not independent verification.**

Of the four gaps checked in Addendum 2, (1) third-party verification and (2) a rebuttal backed by data were again not found in this round of research.

If the list is published and summaries of the evidence are given, this chapter may for the first time be able to read what the accusations contain.<br/>
This book will add to the record at that point. Until then, it does not pass judgment.

*The description of the bill was confirmed in Section 6 of the text that passed both chambers (Enrolled Bill), as published on the Library of Congress's Congress.gov. The President's statement was confirmed through reporting and a repost of his own message.*

### References

1. Anthropic, “Detecting and preventing distillation attacks” (approximately 24,000 fraudulent accounts / more than 16 million interactions involving DeepSeek, Moonshot, and MiniMax) *[Interested Party]*
   <https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks>
2. Forbes, “OpenAI Believes DeepSeek ‘Distilled’ Its Data For Training” (January 29, 2025)
   <https://www.forbes.com/sites/siladityaray/2025/01/29/openai-believes-deepseek-distilled-its-data-for-training-heres-what-to-know-about-the-technique/>
3. Dario Amodei, “The Adolescence of Technology” (2026; chip export controls are “a great example … [that] mostly just work”)
   <https://darioamodei.com/essay/the-adolescence-of-technology>
4. Nathan Lambert, *Interconnects*, “6 Months to Live for Open Models” (July 12, 2026; banning open models harms good-faith actors / distillation controversy as regulatory capture)
5. Nathan Lambert & Florian Brand (Interconnects), “Open models recap: more on Kimi K3, Qwen 3.8, Xi’s WAIC speech, distillation, the open-closed gap, and what’s next” (July 22, 2026; RL-stage distillation is impractical on both cost and latency; that the strongest model is the best teacher is unestablished in the literature; the state-of-the-art open SFT dataset is built on QwQ-32B)
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>
6. Paddo, “Distillation Is Not Scraping: Why the Internet’s Favourite Take Is Wrong” (July 2026)
   <https://paddo.dev/blog/distillation-is-not-scraping/>
7. OpenAI, “OpenAI’s comment to the NTIA on open model weights” (submitted March 2024)
   <https://openai.com/global-affairs/openai-s-comment-to-the-ntia-on-open-model-weights/>
8. Anthropic, “Final Anthropic Response to Docket Number NTIA-2023-0009” (submitted March 2024)
   <https://downloads.regulations.gov/NTIA-2023-0009-0233/attachment_1.pdf>
9. Lawfare, “Responding to AI Distillation Without Panic”
   <https://www.lawfaremedia.org/article/responding-to-ai-distillation-without-panic>

(Added on September 25, 2026)<br/>
10. Nathan Lambert (Interconnects), “The current balance of power in open models” (September 21, 2026; prepared remarks for a Congressional briefing / estimate that fully preventing distillation would widen the gap by only 1–2 months)
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

(Added on December 5, 2026)<br/>
11. Anthropic, "Detecting and countering misuse of AI: September 2026" (September 10, 2026; covers December 2025 to August 2026 / Moonshot: almost 300,000 customer requests relayed over ten days, mostly to Opus, via 5,380 fraudulent accounts (most apparently in Singapore and Japan), over 23 million exchanges May–July 2026 / Alibaba over 151 million / DeepSeek over 12.1 million in 14 days / Z.ai over 3.4 million in 17 days) [party-to-the-claim]
    <https://www.anthropic.com/threat-intelligence-report-september-2026>
12. TechCrunch, "Anthropic details distillation campaigns from Alibaba, Moonshot AI, and DeepSeek" (September 10, 2026)
    <https://techcrunch.com/2026/09/10/anthropic-details-distillation-campaigns-from-alibaba-moonshot-ai-and-deepseek/>
13. NSA, CISA, FBI, "China-Based Artificial Intelligence Companies Conducting Distillation Campaigns Against U.S. AI Companies (AA26-251A)" (September 8, 2026; names six companies) [party-to-the-claim]; confirmed by this book through summaries
    <https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a>
14. Cloud Security Alliance, "CISA Advisory: China's Industrial-Scale AI Distillation Campaign" (September 18, 2026; summary of AA26-251A / recommends serving degraded responses / CSA has not independently verified the claims)
    <https://labs.cloudsecurityalliance.org/research/csa-research-note-china-ai-distillation-campaign-20260918-cs/>
15. P.K. Sharma, "Anthropic says Kimi users got Claude's answers without being told" (notes that Moonshot's September 12 statement did not address Anthropic's claims / no third-party verification found)
    <https://www.pk-sharma.com/briefing/anthropic-says-moonshot-served-claude-as-kimi>
16. VOA, "US curbs on overseas computing could delay flagship Chinese SI models" (December 3, 2026; Moonshot told Chinese media Kimi K3's improvements came from architecture changes and denied distillation)
    <https://www.voanews.com/a/us-curbs-on-overseas-computing-could-delay-flagship-chinese-si-models-20261203/8230914.html>

(Added on December 27, 2026)<br/>
17. U.S. Congress, "S.6088 - Export Controls Modernization Act of 2026" (Enrolled Bill; presented to the President December 21, 2026 / Section 6: definition of model extraction attack, determination within 90 days, report and Entity List decision within 210 days, publication of the AI Model Extraction Attackers List, notice and opportunity to respond before listing)
    <https://www.congress.gov/bill/119th-congress/senate-bill/6088/text>
18. CNBC, "Trump says he will let export-control bill become law without his signature" (December 27, 2026)
    <https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html>
19. Political.org, "Trump Won't Sign Chip Export Bill but Will Let It Become Law" (December 27, 2026; expected to become law on January 1, 2027)
    <https://political.org/2026/12/27/trump-wont-sign-chip-export-bill-but-will-let-it-become-law/>

*The research for this book found none of the following: (1) third-party verification of Anthropic’s accusation; (2) an official, technically substantiated rebuttal from Moonshot, DeepSeek, or MiniMax; (3) a quantitative decomposition of distillation’s contribution to performance gains; or (4) an independent audit of the claim that DeepSeek trained for $5.5 million. Because Amodei’s 2023 Senate testimony could not be verified verbatim from a primary source, the book avoids asserting its exact content.*

<br/>

---
# Chapter 7: Every Review Has an Outside

On June 12, 2026, Claude Fable 5 became unavailable worldwide.<br/>
A U.S. government export-control directive had been triggered by cybersecurity concerns based on an Amazon report.<br/>
The model returned on June 30. Anthropic published “Redeploying Claude Fable 5” on July 1.

**For roughly three weeks, the model regarded as the world’s most capable disappeared from the market.**

Around the same time, the general release of OpenAI’s GPT-5.6 was delayed and replaced with a preview for a limited set of government-approved partners.

Kimi K3, meanwhile, **was not stopped for a single day**.

## Legally, No Review Exists

We must read the legal text precisely.

U.S. Executive Order 14409, signed on June 2, 2026, directed the government to:<br/>
establish classified benchmarks **within 60 days**,<br/>
and design a **voluntary framework** that could include government access up to **30 days before release**.

At the same time, the same executive order explicitly states:

> **“Nothing … shall be construed to authorize … mandatory governmental licensing, preclearance, or permitting.”**

**Mandatory licensing is explicitly rejected.**<br/>
As a matter of law, there is no system requiring a model to pass government review before release.

Yet Fable 5 was halted for three weeks.<br/>
GPT-5.6 was delayed.

**The legal text and operational reality are different.**<br/>
This is the structure I have called “invisible review.”<br/>
No one formally approves the release. No one is legally compelled to comply. **Yet it is not the case that no one complies.**

## The Outside of Review Is Not Even Written into the Law

Here lies the core of the chapter.

EO 14409 does **not explicitly exclude open weights**.<br/>
Its scope can be read to include the development, publication, release, and distribution of “new AI models, including frontier models.”<br/>
Open weights may therefore fall within its legal reach.

But what about practical enforceability?

**The temporary suspension of Fable 5 proved that when a model is delivered through an API, the government can pull the kill switch.**<br/>
Anthropic runs the model on its own servers. Therefore it can be stopped.

Suppose Kimi K3’s weights are released on July 27.<br/>
At that moment, they can be copied across the internet without limit.<br/>
**They reside on no single company’s server. No one can stop them.**

This is the decisive difference from semiconductors.<br/>
Physical chips can be stopped at a port.<br/>
**Weight files cross borders at the speed of light.**

In the research for this book, **I found no government or independent study quantifying how effectively export controls can contain the circulation of weight files**.<br/>
The UK AI Security Institute states that safeguards can be removed from open models **quickly and cheaply**,<br/>
but it does not evaluate whether **distribution itself can be stopped**.

```mermaid
graph LR
    A["EO 14409 (2026/6/2)<br/>──────<br/>Classified benchmarks within 60 days<br/>Government access up to 30 days before release<br/>Voluntary framework"] --> B["Legal text<br/>──────<br/>'Shall not authorize mandatory licensing,<br/>preclearance, or permitting'<br/>No formal review exists"]
    A --> C["Operational reality<br/>──────<br/>Fable 5: halted 6/12–6/30 (~3 weeks)<br/>GPT-5.6: general release delayed<br/>Review functions in practice"]
    B --> D{"Invisible review<br/>──────<br/>No formal approval<br/>Yet not everyone declines to comply"}
    C --> D
    D --> E["Inside the review<br/>──────<br/>Models running on company servers<br/>= kill switch works"]
    D --> F["Outside the review<br/>──────<br/>Kimi K3: halted 0 days<br/>Weights cross borders at light speed"]
    F --> G["Regulation works only on actors who comply"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style E fill:#2E4756,stroke:#5B8FA8,color:#E8F1F5
    style F fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
    style G fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
```

## Only the Good-Faith Side Is Harmed

Nathan Lambert’s proposition—**banning open models does not create safety; it only harms the good-faith side**—is demonstrated here.

Only those located where they can be stopped are stopped.<br/>
Anthropic was halted. OpenAI delayed.<br/>
**The actors who cooperated fell behind.**

And this structure produces an unintended consequence.<br/>
**Countries and companies outside the U.S.–China sphere, seeking to avoid sanctions risk, move toward open weights that cannot be shut off from abroad.**<br/>
The three-week disappearance of Fable 5 gave the concept of AI sovereignty its most persuasive argument yet.

“Can our mission-critical operations be stopped for three weeks by the decision of another country’s government?”<br/>
At present, only open weights can answer: “No.”

And in July 2026, this structure took on a far more concrete form.

Hugging Face reported the case.<br/>
They detected an agent attacking their system and tried to analyze its behavior.<br/>
(Corrected on September 25, 2026)<br/>
**They attempted the analysis with frontier models offered through commercial APIs—according to Hugging Face’s technical report, Claude Opus and Fable—but guardrails blocked most of the work.**<br/>
(The first edition read “GPT and Claude.” Hugging Face’s own reports name Anthropic’s Claude Opus and Fable; GPT is not named.)<br/>
The act of analyzing attack code was itself refused by the safety machinery.

So they used GLM instead—a less capable model, but one without guardrails against this kind of defensive work.

**A U.S. company had to rely on an inferior model to defend itself.**

Lambert offers this as the strongest argument against a ban.<br/>
Suppose the best Chinese open-weight models were prohibited for use by U.S. companies.<br/>
The defenders would lose their means of improvement; the attackers, worldwide, would keep improving.<br/>
**Structurally, one would be choosing a design in which defense does not improve and only offense does.**<br/>
That, he argues, is when cyber risk would become real.

He also warns about the form the restriction is taking.<br/>
The threat of legal action without a clear legal pathway—<br/>
in effect, **a shadow ban**.<br/>
Because what is prohibited is never defined, companies restrict themselves.

As Chapter 6 showed, distillation's contribution has never been measured, and its mechanism remains unexplained.<br/>
On that foundation, an undefined prohibition has begun to act on the field.

## Europe Does Not Open Unconditionally Either

The European Union takes a different approach.

The EU AI Act’s obligations for general-purpose AI (GPAI) began to apply on August 2, 2025, and **enforcement authority takes effect on August 2, 2026**.<br/>
European Commission guidelines explicitly state that **open-source providers are exempt from certain obligations**.

But **the exemption is not unconditional**.<br/>
Models deemed to present “systemic risk”—including those trained above thresholds such as 10^25 FLOPs—lose the exemption **even if they are open source**.<br/>
Notification duties, compliance requirements, and the enforcement framework remain.

In the EU, therefore, “open means free” does not hold.<br/>
How frontier-class open weights are treated depends on **the license form and the systemic-risk determination**.

## What Becomes Clear on August 1?

The 60-day deadline under EO 14409 falls around August 1, 2026.<br/>
At that point, agencies including the NSA are expected to define thresholds for “covered frontier models.”

**The specific criteria—the cyber-capability thresholds and the compute levels in FLOPs used for classification—were part of a classified process and could not be located in the research for this book.**

The book can therefore say only this:<br/>
**On August 1, an institutional dividing line will be drawn across the industry. But no one yet knows where.**

One conclusion can be stated confidently.<br/>
**The United States did not immediately ban open weights outright, but it did turn toward pulling frontier models into a national-security framework.**<br/>
That follows directly from the language of the executive order.

One conclusion cannot yet be stated.<br/>
**Whether the post-August framework will legally prohibit the general release of frontier-class open weights.**<br/>
The current framework is based primarily on voluntary cooperation, and **no legal or technical mechanism has been established that can fully prevent physical diffusion**.

The next chapter looks at what is happening outside that framework.<br/>
**On the same day Kimi K3 was announced, openness became the language of the state.**

## Addendum (September 25, 2026): The Primary Documents Existed

(Added on September 25, 2026)<br/>
In the note to this chapter’s references, this book stated that it could not locate a primary report from Hugging Face itself.<br/>
Such documents exist. Hugging Face published an incident disclosure on July 16, 2026, and a technical timeline on July 27.

The disclosure states the following.<br/>
For the log analysis, they first used frontier models behind commercial APIs, and the requests were blocked by the providers’ safety guardrails.<br/>
Those guardrails could not distinguish an incident responder from an attacker.<br/>
They therefore ran the analysis on the open-weight **GLM-5.2**, on their own infrastructure.<br/>
They cite a second benefit: **no attacker data, and none of the credentials it referenced, left their environment.**

The July 27 technical report revealed two further facts.<br/>
First, the models they reached for first were **Claude Opus and Fable**, which refused a large part of the analysis.<br/>
Second, the attack was carried out by **an agent driven by OpenAI models** during an internal OpenAI evaluation—one in which production safety classifiers had been deliberately disabled to measure raw capability.

The picture is sharper than Lambert’s proposition.<br/>
**A closed model with its safeguards removed attacked; closed models with safeguards refused to help defend; an open-weight model carried the defense.**<br/>
In his September 2026 briefing to Congress, Lambert cites this case as evidence that restricting access to strong Chinese open-weight models would set back American businesses.

## Addendum 2 (December 5, 2026): The Outside of Review Was Settled—Behind Closed Doors

(Added on December 5, 2026)<br/>
This chapter wrote that at EO 14409's 60-day deadline (August 1, 2026), the criteria for "covered frontier models" would take concrete form.<br/>
The deadline has passed. **The framework was completed. But it was not published.**

### A Seven-Page Document

According to reporting, the framework was completed by the August 1 deadline and shown to companies.<br/>
Axios reported that the framework defines a "covered frontier model" as closed-source, state-of-the-art, and posing national security risks.<br/>
Reuters reported that administration advisers told companies they would not safety-test open weights.<br/>
Both are [press] reports, not facts confirmed in the framework's text.

The advocacy group Protect Democracy sued under the Freedom of Information Act (FOIA) for disclosure of the framework's text.<br/>
On October 30, the White House Office of the National Cyber Director (ONCD) identified about 60 pages of related records and withheld all of them.<br/>
According to reporting, they include a seven-page document titled "Voluntary AI Framework for Covered Models," dated July 31, 2026.<br/>
The grounds cited for withholding included national security, the Cybersecurity Information Sharing Act, and confidential commercial information. The lawsuit continues.

This chapter wrote, "The outside of review is not even written into the law."<br/>
If the reporting is correct, open weights were placed outside review.<br/>
**The document that drew that line runs seven pages, and not one page has been published.**

### Europe Began Enforcing

The European Commission's enforcement powers over GPAI obligations under the EU AI Act took effect on August 2, 2026.<br/>
On August 29, the AI Office issued its first formal requests for information (RFIs).<br/>
The recipients have not been named. Whether any open-weight providers are among them is unknown.

### What Was to Be Settled Six Days Later

As of July 18, 2026, the Epilogue listed three things "to be settled six days later."<br/>
The July 27 weight release was settled.<br/>
The August 1 criteria were decided but not published.<br/>
The August 2 enforcement powers took effect, but against whom they have been used has not been made public.

**Of the three, only one was settled in a form that can be checked from outside.**

*The content of ONCD's response (about 60 pages, withheld in full, the seven-page document dated July 31, the FOIA exemptions) is based on reporting (Captain Compliance, November 3, 2026, among others). This book has not directly reviewed the court record.*

## Addendum 3 (December 27, 2026): The Inside and the Outside of Review Appeared in the Same Complaint

(Added on December 27, 2026)<br/>
Addendum 2 wrote that the seven-page document that placed open weights outside review had not had a single page published.<br/>
This book's research found neither publication of the text nor a court ruling by December 27.

Meanwhile, there was another development.<br/>
On December 16, 2026, the attorneys general of four states—Rhode Island, Kentucky, New Mexico, and New Hampshire—sued AI companies in federal court.

| Defendants | How they mainly release their models |
|---|---|
| OpenAI, Anthropic, Google, SpaceX | Mainly closed |
| Meta, Alibaba | Both closed and open-weight |
| DeepSeek, Moonshot AI, Z.ai | Open-weight |

The states are asking for safety oversight by an independent body.<br/>
According to reporting, they also seek a halt to the training and release of high-risk models until independent experts confirm that they are safe.<br/>
OpenAI and Anthropic say they support stronger oversight but disagree with the claims in the suit.

This chapter wrote that review applies only to closed models and that open weights sit outside it.<br/>
**This lawsuit does not distinguish between the inside and the outside.**<br/>
If it succeeds, the place called "outside" will itself become smaller.<br/>
For now, though, a suit has only been filed. How far an order from a U.S. court would reach companies in China is also unknown.

*The description of the lawsuit is based on reporting by CNBC and NPR. The complaint was not directly reviewed. The classification of release practices in the table is this book's own.*

### References

1. The White House, “Promoting Advanced Artificial Intelligence Innovation and Security” (June 2, 2026; EO 14409 / classified benchmarks within 60 days / government access up to 30 days before release / voluntary framework / **“Nothing … shall be construed to authorize … mandatory governmental licensing, preclearance, or permitting”**)
   <https://www.whitehouse.gov/presidential-actions/2026/06/promoting-advanced-artificial-intelligence-innovation-and-security/>
2. Anthropic, “Redeploying Claude Fable 5” (July 1, 2026; global suspension from June 12 through June 30)
   <https://www.anthropic.com/news/redeploying-fable-5>
3. The White House, “White House Launches Gold Eagle Initiative for Unprecedented Cybersecurity Vulnerability Coordination” (July 2026)
   <https://www.whitehouse.gov/releases/2026/07/white-house-launches-gold-eagle-initiative-for-unprecedented-cybersecurity-vulnerability-coordination/>
4. UK AI Security Institute, “Frontier AI Trends Report” (July 2026; safeguards on open models can be removed **quickly and cheaply** / closed models are easier to monitor and enforce)
   <https://www.aisi.gov.uk/frontier-ai-trends-report>
5. European Commission, “Guidelines for providers of general-purpose AI models” (GPAI obligations apply from August 2, 2025 / **enforcement authority takes effect August 2, 2026** / open source receives partial, not total, exemptions)
   <https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers>
6. NTIA, “Dual-Use Foundation Models with Widely Available Model Weights” (July 30, 2024)
   <https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report>
7. NTIA, “Policy Approaches” (discussion of distribution bans, export controls, licensing, and API restrictions)
   <https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report/policy-approaches-recommendations/policy-approaches>
8. Council on Foreign Relations, “Assessing Trump’s Executive Order on AI Oversight”
   <https://www.cfr.org/articles/assessing-trumps-executive-order-on-ai-oversight>
9. Nathan Lambert & Florian Brand (Interconnects), “Open models recap: more on Kimi K3, Qwen 3.8, Xi’s WAIC speech, distillation, the open-closed gap, and what’s next” (July 22, 2026; Hugging Face’s attack analysis blocked by GPT and Claude guardrails, forcing use of GLM; a ban degrades only the defensive side; warning on shadow-ban style restriction)
   <https://www.interconnects.ai/p/open-models-recap-more-on-kimi-k3>

(Added on September 25, 2026)<br/>
10. Hugging Face, “Security incident disclosure — July 2026” (July 16, 2026; frontier models behind commercial APIs were blocked by safety guardrails; analysis run on GLM-5.2 on Hugging Face’s own infrastructure)
    <https://huggingface.co/blog/security-incident-july-2026>
11. Hugging Face, “Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident” (July 27, 2026; Claude Opus and Fable, used first, refused most of the analysis / the attack came from an agent in an internal OpenAI evaluation with production safety classifiers disabled)
    <https://huggingface.co/blog/agent-intrusion-technical-timeline>
12. Nathan Lambert (Interconnects), “The current balance of power in open models” (September 21, 2026; prepared remarks for a Congressional briefing / cites the Hugging Face case as an example of how restricting Chinese open weights would set back American businesses)
    <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

(Added on December 5, 2026)<br/>
13. Adam Conner (Lawfare), "The Many Open Questions About the Trump Administration's New De Facto AI Model Licensing System" (October 13, 2026; the framework was completed by August 1 but withheld / reportedly applies only to closed models / the government agreed to release the text by October 30)
    <https://www.lawfaremedia.org/article/the-many-open-questions-about-the-trump-administration-s-new-de-facto-ai-model-licensing-system>
14. Ground Truth, "The White House's Open-Weight Carve-Out Is a Private Briefing, Not a Published Rule" (August 4, 2026; Axios: covered models defined as closed-source / Reuters: no safety testing of open weights)
    <https://groundtruth.day/news/the-white-house-open-weight-carve-out-has-not-been-published.html>
15. Captain Compliance, "The White House Found 60 Pages on How It Vets Frontier AI. It Released None of Them" (November 3, 2026; on October 30, ONCD withheld about 60 pages in full / "Voluntary AI Framework for Covered Models," dated July 31, 2026, seven pages / FOIA exemptions 1, 3, 4, and 5)
    <https://captaincompliance.com/news/white-house-withholds-ai-model-vetting-framework-foia-lawsuit/>
16. Matheson, "The European Commission's first use of AI Act enforcement powers" (September 25, 2026; the AI Office issued its first formal RFIs on August 29 / recipients not disclosed)
    <https://www.matheson.com/insights/the-european-commissions-first-use-of-ai-act-enforcement-powers/>

(Added on December 27, 2026)<br/>
17. CNBC, "Anthropic, OpenAI, Meta, SpaceX, Alphabet sued by four states over safety concerns" (December 16, 2026)
    <https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html>
18. NPR, "States sue OpenAI, Meta, Anthropic and Chinese AI giants over 'catastrophic' risks" (December 16, 2026)
    <https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic>

*The Hugging Face case is based on a mention within the Interconnects discussion. This book was unable to locate a primary report from Hugging Face itself; the existence and details of the case require further primary confirmation.*<br/>
(Added on September 25, 2026)<br/>
*Primary documents from Hugging Face itself (References 10 and 11) have since been confirmed. The existence of the case is established by primary sources; details are given in this chapter’s addendum.*

*The cyber-capability and compute thresholds for “covered frontier models,” due around August 1, 2026 under EO 14409, could not be confirmed because the process was classified. The research also found no quantitative study of how effectively export controls can contain the circulation of model-weight files.*
(Added on December 5, 2026)<br/>
*The framework was later reported to have been completed as a seven-page document dated July 31, 2026, but its text was withheld in full on October 30, 2026. The criteria still cannot be confirmed. Details are in Addendum 2 to this chapter.*

<br/>

---

# Chapter 8: The Day Openness Became the Language of the State

July 17, 2026.<br/>
The same day Kimi K3 was announced.

At the opening ceremony of the World Artificial Intelligence Conference (WAIC) in Beijing, Xi Jinping delivered a speech.<br/>
It included this passage:

> **“encourage open source, openness, collaboration and sharing”**

In the same speech, he promised<br/>
**5,000 opportunities for AI training and seminars** for developing countries over the next five years.

**The same day.**<br/>
On the day the world’s largest open-weight model appeared, openness became the language of the state.

## The Center of Gravity in the Developer Ecosystem Had Already Shifted

This is not merely symbolic. There are numbers.

The **ATOM Report**—*The ATOM Report: Measuring the Open Language Model Ecosystem*, published on arXiv—<br/>
tracks model downloads on Hugging Face.

Its conclusion is clear.<br/>
(Corrected on September 25, 2026)<br/>
**In late July 2025, downloads of Chinese models surpassed downloads of U.S. models.**<br/>
(The first edition read “August 2025.” In the ATOM Report’s charts, the month labeled “Aug 25” denotes cumulative downloads through July 31.)<br/>
By March 2026, the totals were **1.15 billion for China and 723 million for the United States**.

This happened before Kimi K3.<br/>
**The center of gravity in the developer ecosystem had already shifted before frontier-class open weights arrived.**

The sequence was therefore the reverse of the common story.<br/>
The world did not begin using Chinese models because China reached the frontier.<br/>
**The frontier arrived after the world was already building applications on Chinese models.**

## Why Open at All?

Why release for free a model developed at astronomical R&D cost?<br/>
Several hypotheses exist.

* **Ecosystem dominance**: if developers worldwide build on Chinese models, China can shape the standard
* **Soft power**: standardizing AI infrastructure across the Global South
* **Circumventing U.S. regulation**: preserving influence through openness under chip embargoes
* **The inverse of semiconductor constraints**: maximizing the impact of efficiency gains developed under scarce compute
* **Mindshare acquisition**: openness as a loss leader, with revenue recovered through high-end APIs and sovereign-AI engagements

U.S. think tanks RAND and CSET analyze this as a **national strategy to circumvent U.S. export controls and capture AI infrastructure standards and soft power in non-U.S.-aligned countries**.

Care is required here.<br/>
**The research for this book found no state document directly supporting the explanation that “China opens its models because it lacks technological room to maneuver.”**<br/>
By contrast, the claim that openness is intentional has **primary political support in Xi Jinping’s speech**.

Even so, the reasons individual companies open their models are multiple: adoption, API funneling, developer lock-in, and international market penetration.<br/>
**They cannot be reduced to a single motive.**<br/>
And **no primary source was found showing the extent to which the state directly commands individual companies’ release decisions**.

## The Capital Structure Cannot Be Traced Through Primary Sources

There is a wide gap between what the media reports about Moonshot’s capital structure and what can be verified.

At the [Reporting] level, Alibaba and Tencent investments, a valuation of roughly $30 billion, a new $2-billion fundraise, and a potential Hong Kong listing have all been reported.<br/>
Zhipu AI is reported to be listed in Hong Kong at a market capitalization of roughly $7.5 billion, and MiniMax is also listed there.

But **the research for this book found no company-issued primary documents or prospectuses substantiating these claims**.<br/>
Likewise, **no transparent financial evidence was found showing how much Chinese government strategic-fund capital sits behind private investment by Alibaba or Tencent, or how it influences decision-making**.

This is a major gap in the subject.<br/>
The story of “open weights as national strategy” is compelling,<br/>
but **the primary financial data needed to substantiate that story does not currently exist in public**.

(Corrected on September 25, 2026)<br/>
In the diagram below, the timing of the reversal in the ATOM Report has been corrected from “August 2025” to “late July 2025.”

```mermaid
graph TD
    A["2026/7/17<br/>The same day"] --> B["Kimi K3 announced<br/>──────<br/>2.8T parameters<br/>World's largest open-weight model"]
    A --> C["Xi Jinping's WAIC speech<br/>──────<br/>'open source, openness,<br/>collaboration and sharing'<br/>5,000 training opportunities over 5 years"]
    D["ATOM Report<br/>──────<br/>Late Jul. 2025: Chinese downloads surpass U.S.<br/>Mar. 2026: China 1.15B vs U.S. 723M"] --> E{"The center had already moved<br/>──────<br/>The ecosystem shifted before<br/>frontier-class capability arrived"}
    B --> E
    C --> E
    E --> F["What cannot be confirmed<br/>──────<br/>Primary documents on corporate capital structures<br/>Financial evidence of state involvement<br/>Deployment data in the Global South"]

    style A fill:#0A0D10,stroke:#2E4756,color:#E8F1F5
    style B fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style C fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style D fill:#8FB8CC,stroke:#BFD9E6,color:#0A0D10
    style E fill:#FFFFFF,stroke:#FFFFFF,color:#0A0D10
    style F fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

## Downloads Are Not Adoption

Another gap must be stated explicitly.

**The research for this book found no data on real-world deployment of Chinese open weights in the Global South—country-level usage shares or adoption counts in sovereign-AI projects.**

Xi Jinping’s speech promised training opportunities, not quantitative deployment data.<br/>
The ATOM Report measured downloads, not production adoption.

**A download is an indicator of intent. Adoption is an indicator of outcome.**<br/>
Confusing the two would repeat, at the geopolitical layer, the same interpretive error dismantled in Chapter 2.

## What the DeepSeek Shock Taught Us

Finally, place one counterexample against this structure.

In January 2025, when DeepSeek claimed it had trained a frontier-class model for a few million dollars, markets panicked.<br/>
**“Vast compute is no longer necessary.” Nvidia lost roughly $600 billion in market capitalization in a single day.**

What followed was the opposite.<br/>
The decline in token prices fully demonstrated the **Jevons paradox**.<br/>
As inference became cheaper, agentic AI—running tens of thousands of loops behind a single task—spread explosively,<br/>
and **total data-center compute demand and electricity consumption expanded far beyond their previous levels**.

**The spread of open weights did not destroy hardware demand. It created it.**

The same pattern is about to repeat.<br/>
“Kimi K3 has arrived. Proprietary is finished.”<br/>
People said the same thing in January 2025—and lost $600 billion.

Caution is also required on safety.<br/>
According to METR’s latest report, dated May 19, 2026,<br/>
**even current frontier models remain far below human experts in the ability of AI agents to evade human oversight, replicate autonomously, or complete severe cyberattacks.**<br/>
At the same time, the capability curve is extremely steep, and national evaluation bodies remain alert.

**Both excitement and fear are currently outrunning the evidence.**

## Addendum (September 25, 2026): Adoption Metrics Have Begun to Appear

(Added on September 25, 2026)<br/>
This chapter stated that the ATOM Report measured downloads, not production adoption.<br/>
In September 2026, in his briefing to the U.S. Congress, Nathan Lambert presented usage-side indicators distinct from downloads.

On OpenRouter, an inference platform that lets users switch among many models, weekly open-model volume grew from about 1 trillion tokens in a week of September 2025 to about 80 trillion tokens per week.<br/>
Over the same period, the share of usage going to Chinese models rose from about 70% to over 80%.<br/>
On OpenCode, an open-source coding agent, about 95% or more of inference volume runs on Chinese models.<br/>
Research papers show the same trend: among arXiv papers in the major machine-learning categories, the share mentioning Alibaba’s Qwen has reached about 30%, above Meta’s Llama at about 21%.

Lambert himself, however, describes these figures as **approximations** of actual usage.<br/>
They exclude inference platforms that do not disclose per-model breakdowns, such as Together AI and Fireworks AI, as well as private enterprise deployments.<br/>
And he states plainly that **there is no good data on how open models are used in countries other than the U.S. and China.**

The gap this chapter identified—deployment data in the Global South—has been confirmed as a gap by the very researcher who measures this field most closely.<br/>
**Adoption metrics have begun to appear inside the U.S. and China. Outside them, no one can yet see.**

## Addendum 2 (October 18, 2026): The Prospectus Is Still Not Visible

(Added on October 18, 2026)<br/>
This chapter placed Moonshot's "potential Hong Kong listing" at the [Reporting] level and recorded that no company-issued primary document could be found.<br/>
On September 3, 2026, Reuters reported that Moonshot had filed **confidentially** for a listing on the Hong Kong Stock Exchange.<br/>
According to three people with knowledge of the plans, the target raise is about US$3 billion, and the valuation in an ongoing funding round is about US$50 billion.<br/>
Moonshot had not replied to a request for comment. Chinese outlet LatePost reported the filing first, the same week.

The valuation this chapter recorded as [Reporting] in July was about US$30 billion. The September reporting says US$50 billion.<br/>
But **this chapter's judgment does not change.**<br/>
A confidential filing, as the name says, does not publish a prospectus.<br/>
A company-issued primary document appears only when the filing turns public and the prospectus is posted on the Hong Kong exchange's site.<br/>
Until then, the valuation, the raise, and the Alibaba and Tencent stakes all remain [Reporting].

This chapter wrote that the primary financial data needed to substantiate the story of "open weights as national strategy" does not currently exist in public.<br/>
**The place where that primary data will first appear has now been identified: the prospectus.**<br/>
When it is posted, one of this chapter's gaps will close. This book will add to the record at that point.

*The facts in this addendum are based on reporting by Reuters (September 3, 2026, Hong Kong; Laurie Chen, Kane Wu, and Yantoultra Ngui) and TechNode (same day). No announcement by Moonshot itself could be confirmed; TechNode reports that Moonshot said it had no comment on the market report and had no information to disclose at this time. In this addendum, the filing itself, the target raise, and the valuation are all treated as [Reporting].*

## Addendum 3 (December 5, 2026): The Language of the State Turned to What Comes Before and After the Weights

(Added on December 5, 2026)<br/>
Under the title "The Day Openness Became the Language of the State," this chapter described openness from China's side.<br/>
In November 2026, the language of the state grew louder on the U.S. side too.<br/>
What it targeted was not the weights themselves.

### Controls on Compute

A rule by the U.S. Commerce Department's Bureau of Industry and Security (BIS) took effect on November 19, 2026.<br/>
It covers certain overseas data centers that remotely provide large amounts of advanced computing power to companies headquartered in China and other restricted jurisdictions.<br/>
According to VOA (December 3), BIS guidance issued on December 1 requires some operators already providing such services to obtain permission by February 17, 2027, to continue.

Reuters (November 26, via VOA) reported that Zhipu's GLM-5.5, originally expected in November, was behind schedule and could slip to the first quarter of 2027 or later under the new rules.<br/>
A person familiar with Moonshot's operations reportedly said that if the company lost all access to overseas computing power, the interval between its major releases could stretch from about six months to more than a year.<br/>
Both are [press] reports.

### Exclusion from Procurement

On November 20, the House Committee on Homeland Security and the House Select Committee on China issued a joint investigative report.<br/>
Among its twelve policy recommendations are these:

* Ban the use of PRC models in federal information systems by statute
* Bar PRC-developed open-weight models from federal contract deliverables and sensitive defense research
* Create a federal program to support trusted domestic open-weight models
* Impose civil and criminal penalties on distillation proxy networks

The report is not binding; lawmakers reportedly plan to advance legislation in early 2027.

### Being Made in the U.S. Became a Selling Point

On December 1, Amazon released Amazon Ergo (Addendum 5 to Chapters 3 and 4).<br/>
According to reporting, AWS CEO Matt Garman described Ergo as a U.S.-built open-weight model.<br/>
CNBC reported that it gives AWS customers a U.S.-made open-weight option as businesses weigh possible U.S. restrictions on the use of Chinese AI models.

This chapter wrote that China made openness the language of the state.<br/>
**In the United States, it is not openness itself but the nationality of the opened weights that is beginning to become the language of the state.**

### Adoption Indicators Still Point to China

In its "State of Open Source" report of November 30 (updated December 3 to add Ergo), Hugging Face wrote that most of the most-liked open models now come from labs based in China, such as Qwen, Kimi, and DeepSeek.<br/>
Derivatives built on Qwen reportedly number over 180,000.<br/>
No breakdown of downloads by country is given. As Addendum 1 to this chapter noted, this too is not a measurement of adoption.

### The Prospectus Is Still Not Visible

Addendum 2 recorded Moonshot's confidential IPO filing as [press].<br/>
Subsequent reporting is as follows:

* Bloomberg (October 6, via Yahoo Finance): Moonshot closed its final private round at a valuation of about $50 billion and is targeting a Hong Kong listing in the first quarter of 2027, considering raising up to $5 billion
* The Wall Street Journal (November 13, as relayed by multiple outlets): Moonshot has begun unwinding its offshore holding structure ahead of the listing

This book's research could not confirm the publication of a prospectus on the Hong Kong exchange.<br/>
**Addendum 2's judgment does not change.** The place where the primary data will first appear is still the prospectus.

### Before the Weights, and After Them

Within this book's records, no measure has stopped the distributed weights themselves.<br/>
What the state has begun to move is **compute**, which sits before the weights, and **procurement**, which sits after them.<br/>
**The state has begun adding new layers to the walls of Privileged Open.**

*The countries subject to the BIS rule and the locations of the covered data centers are not specified in the sources this addendum consulted. The House report's recommendations are based on a summary in reporting (CASRAI, November 21, 2026); the report's text was not directly reviewed in this addendum. All statements about Moonshot's IPO are [press].*

## Addendum 4 (December 27, 2026): The Hand of the State Reached for the Weights Themselves

(Added on December 27, 2026)<br/>
Addendum 3 wrote that what the state had begun to move was compute, which sits before the weights, and procurement, which sits after them.<br/>
It also recorded that no measure had stopped the distributed weights themselves.<br/>
In December came the first bill in this book's records aimed at what lies between the two: **the distribution of weights**.

```mermaid
flowchart TD
    A["Before the weights: compute<br/>──────<br/>S. 6088 (passed both chambers)<br/>Licenses even for use through the cloud"] --> B["The weights themselves: distribution<br/>──────<br/>TRACE Act (introduced)<br/>Identity registration to download"]
    B --> C["After the weights: procurement<br/>──────<br/>House report (recommendation)<br/>Ban on Chinese models in federal systems"]

    style A fill:#5B8FA8,stroke:#8FB8CC,color:#0A0D10
    style B fill:#FFFFFF,stroke:#2E4756,color:#0A0D10
    style C fill:#1C2A33,stroke:#2E4756,color:#BFD9E6
```

### Before: Compute Through the Cloud

Besides the distillation provisions covered in Addendum 3 to Chapter 6, S. 6088, passed by both chambers, contains provisions on compute.<br/>
When companies headquartered in countries of concern, among others, use controlled chips, a license is required even if the use is over a network, such as through a cloud service.<br/>
The Commerce Department must issue final regulations within 60 days of enactment. Those regulations will set the scale at which the requirement applies.

What Addendum 3 recorded was a Commerce Department rule. **If the bill becomes law, the basis for licensing compute moves from an agency rule to a statute.**

There is movement on the Chinese side as well. Moonshot wrote that Kimi K3.2 Flash, announced on December 22, has been optimized for chips including Huawei's Ascend 950DT and T-Head's Zhenwu M890. This is a statement by a [party-to-the-claim].

### The Door: Identity Registration to Download Weights

On December 9, 2026, Representatives Gottheimer (Democrat) and Moolenaar (Republican) introduced the TRACE Act (H.R. 11301) in the House.<br/>
It covers models developed by companies in China and other countries that are above a size to be set by the Commerce Department or are designated by it, among others.

* **Those who download**: register their name, country, affiliation, and a verified email address and phone number
* **Those who upload**: individuals need a government ID; organizations need formation documents and verification of their beneficial owners
* **Records**: the date, time, IP address, and which model was transferred
* **Penalties**: up to $50,000 per violation for a distribution site

It reaches beyond the original models. **Derivatives** made by fine-tuning, distilling, or quantizing them are also covered.<br/>
The sponsors' release names Hugging Face and GitHub as examples of the sites concerned. A site that serves users in the United States is covered even if it is based elsewhere.

The bill does not ban downloads. It also states that it does not authorize denying access to a user who has registered as required.<br/>
Even so, if it became law, the meaning of open weights would change.<br/>
**That anyone could take the weights home without giving a name was a premise of open weights. This bill puts its hand on that premise.**

For now, however, the bill has only been introduced. It has been referred to committee, and no vote has been held.<br/>
The 119th Congress ends on January 3, 2027. If the bill is not enacted by then, it dies and would have to be reintroduced in the next Congress.

### The Prospectus Is Still Not Visible

On Moonshot's IPO, this book's research could not confirm the publication of a prospectus by December 27.<br/>
**Addendum 2's judgment does not change.**

### All Three Stages Are Now in View

In Addendum 3, the hand of the state was reaching for what comes before and after the weights.<br/>
December's bill filled in the middle that remained.<br/>
**The stage before has passed both chambers, the middle has been introduced, and the stage after has been recommended. They are at different points, but the state has begun to lay its hand on all three.**

This chapter wrote about the day openness became the language of the state.<br/>
What is now being written in the United States is the language of attaching conditions to openness.

*The descriptions of S. 6088 and the TRACE Act were both confirmed in the bill texts published on Congress.gov. The President's response is recorded in Addendum 3 to Chapter 6. The statement on Moonshot's IPO rests on information found by search up to late December; the Hong Kong exchange's site was not directly checked.*

### References

1. CGTN, “Full text: Xi’s keynote speech at the 2026 WAIC opening ceremony” (July 17, 2026; **“encourage open source, openness, collaboration and sharing”** / **5,000 AI training and seminar opportunities** for developing countries over five years)
   <https://news.cgtn.com/news/2026-07-17/Full-text-Xi-s-keynote-speech-at-the-2026-WAIC-opening-ceremony-1OQSfeoRvUs/p.html>
(Corrected on September 25, 2026)<br/>
2. arXiv, “The ATOM Report: Measuring the Open Language Model Ecosystem” (Hugging Face downloads: **Chinese models surpassed U.S. models in late July 2025** / March 2026: China 1.15B vs U.S. 723M)
   <https://arxiv.org/html/2604.07190v2>
3. RAND / CSET, “Open Models, Soft Power, and the Spectrum of U.S.-China Artificial Intelligence Competition”
   <https://cset.georgetown.edu/wp-content/uploads/RAND_PEA4686-1.pdf>
4. METR, “Frontier Risk Report (February to March 2026)” (May 19, 2026; autonomous destructive activity and evasion of oversight remain far below human-expert capability)
   <https://metr.org/blog/2026-05-19-frontier-risk-report/>
5. PIIE, “How the AI boom shrugged off the DeepSeek shock and keeps gaining steam” (2026)
   <https://www.piie.com/blogs/realtime-economics/2026/how-ai-boom-shrugged-deepseek-shock-and-keeps-gaining-steam>
6. Stanford Cyber Policy Center, “Taking Stock of the DeepSeek Shock”
   <https://cyber.fsi.stanford.edu/publication/taking-stock-deepseek-shock>
7. Red Hat, “Why agentic AI needs an open inference stack” (falling inference costs and expanding agent demand)
   <https://www.redhat.com/en/blog/why-agentic-ai-needs-open-inference-stack>

(Added on September 25, 2026)<br/>
8. Nathan Lambert (Interconnects), “The current balance of power in open models” (September 21, 2026; prepared remarks for a Congressional briefing / Chinese share on OpenRouter about 70% → over 80% / about 95% or more on OpenCode / arXiv mentions: Qwen about 30%, Llama about 21% / no data for countries other than the U.S. and China)
   <https://www.interconnects.ai/p/the-current-balance-of-power-in-open>

(Added on October 18, 2026)<br/>
9. Reuters, "Chinese AI firm Moonshot files confidentially for Hong Kong IPO, sources say" (September 3, 2026, Hong Kong / three people with knowledge of the plans / target raise about US$3 billion / valuation about US$50 billion in an ongoing round / Moonshot had not replied to a request for comment / first reported by LatePost; URL is a republication by WTVB)
   <https://wtvbam.com/2026/09/03/chinese-ai-firm-moonshot-files-confidentially-for-hong-kong-ipo-sources-say/>
10. TechNode, "Moonshot AI reportedly submits confidential Hong Kong IPO filing" (September 3, 2026 / confidential A1 application / reported fundraising at a pre-money valuation of about US$50 billion / Moonshot "had no comment on the market report")
   <https://technode.com/2026/09/03/moonshot-ai-reportedly-submits-confidential-hong-kong-ipo-filing/>

(Added on December 5, 2026)<br/>
11. VOA, "US curbs on overseas computing could delay flagship Chinese SI models" (December 3, 2026; the BIS rule took effect November 19 / December 1 guidance requires some operators to obtain permission by February 17, 2027 / Reuters (November 26): GLM-5.5 delayed; Moonshot's release interval could stretch beyond a year)
    <https://www.voanews.com/a/us-curbs-on-overseas-computing-could-delay-flagship-chinese-si-models-20261203/8230914.html>
12. CASRAI, "House Committees Flag Chinese Open-Weight AI Models as Cursor Weighs Phasing Out Kimi K2.5" (November 21, 2026; the November 20 joint report of the House Committee on Homeland Security and the House Select Committee on China / twelve policy recommendations / not binding)
    <https://casrai.org/news/house-committees-cursor-chinese-open-weight-ai-models-report-2026>
13. GovCon Wire, "AWS Launches Open Weight Amazon Ergo Model for Coding, Agentic AI" (AWS CEO Garman described Ergo as a U.S.-built open-weight model / cites CNBC's reporting)
    <https://www.govconwire.com/articles/aws-amazon-ergo-open-weight-model-bedrock-agentic-ai>
14. Hugging Face, "State of Open Source on Hugging Face: Fall 2026" (November 30, 2026, updated December 3 / most of the most-liked open models come from labs in China / over 180,000 Qwen derivatives)
    <https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>
15. Yahoo Finance, "Moonshot AI targets Hong Kong IPO in early 2027 at $50B valuation" (October 6, 2026; citing Bloomberg, a first-quarter 2027 listing target / up to $5 billion)
    <https://finance.yahoo.com/technology/ai/articles/moonshot-ai-targets-hong-kong-121906680.html>
16. TechFlow, "Moonshot AI Unwinds Offshore Structure, Plans Hong Kong IPO in Early 2027" (November 13, 2026; citing the WSJ, unwinding of the offshore holding structure)
    <https://www.techflowpost.com/en-US/newsletter/144526>

(Added on December 27, 2026)<br/>
17. U.S. Congress, "S.6088 - Export Controls Modernization Act of 2026" (Section 2: license required for use of controlled chips by persons headquartered in countries of concern, among others, including use over a network / final regulations within 60 days of enactment)
    <https://www.congress.gov/bill/119th-congress/senate-bill/6088/text>
18. U.S. Congress, "H.R.11301 - TRACE Act" (introduced December 9, 2026; referred to the House Committee on Energy and Commerce / registration required to upload or download covered models / derivatives included)
    <https://www.congress.gov/bill/119th-congress/house-bill/11301/text>
19. Office of Rep. Josh Gottheimer, "Gottheimer, Moolenaar Introduce Bipartisan Legislation to Stop Cybercriminals from Using Open-Source AI Hacking Tools" (December 9, 2026; names Hugging Face and GitHub as examples)
    <https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools>
20. Moonshot AI, "Kimi K3.2 Flash Tech Blog" (optimization for chips including Huawei Ascend 950DT and T-Head Zhenwu M890) *[party-to-the-claim]*
    <https://www.kimi.com/en/blog/kimi-k3-2-flash>
21. Ismail Hakki Eren, "Moonshot AI Reportedly Files for Hong Kong IPO, Eyes Early 2027" (as of December 21, 2026, no public prospectus and no listing date)
    <https://ismailhakkieren.com/en/blog/moonshot-ai-hong-kong-ipo-filing-2027>

*Claims concerning the capital structures of Moonshot, Zhipu, and MiniMax—including Alibaba/Tencent investment, a $30-billion valuation, and Hong Kong listing plans—remained at the [Reporting] level and could not be verified through company-issued primary documents. The research also found no financial evidence showing the flow or decision-making influence of Chinese government strategic funds, and no deployment data for open weights in the Global South, such as country-level usage shares or sovereign-AI adoption counts.*

<br/>

---
# Epilogue: Beyond Privileged Open

## Eight Walls, All Saying the Same Thing

Across eight chapters, this book has examined eight walls.

| Chapter | Wall | What fails to cross |
|---|---|---|
| Chapter 1 | The wall of distance (collapsed) | The conventional six months was three to four months when measured |
| Chapter 2 | The wall of measurement | Most numbers are self-reported: Verified 0 / Self-reported 9 |
| Chapter 3 | The wall of physics | 64 accelerators and 1.4–5.6 TB; the open door is too heavy |
| Chapter 4 | The wall of institutions | The license text is unconfirmed; what cannot be reproduced cannot be called verified |
| Chapter 5 | The wall of revenue | Intelligence stopped being the product, but the industry did not collapse |
| Chapter 6 | The wall of evidence | Distillation is discussed most and verified least |
| Chapter 7 | The wall of review | No review exists in law, yet a model stopped for three weeks; the outside cannot be stopped |
| Chapter 8 | The wall of nations | Openness became the language of the state, but no one has measured real deployment |

The walls expand from matter to discourse, from individuals to states.<br/>
Yet at every layer, the same proposition repeats.

**The frontier opened. But it did not become “open.”**

## Three Anticipated Objections

### Objection 1: “Once the weights are released on July 27, Privileged Open will disappear.”

It will not.<br/>
Even after the weights are distributed, the 64-accelerator requirement remains. The 1.4–5.6 TB mass remains.<br/>
If the license contains threshold clauses, the largest commercial users will face the most conditions.<br/>
**What disappears is unverifiability, not inaccessibility.**

Indeed, the debate will become more precise after July 27.<br/>
Once Artificial Analysis, Vals AI, METR, and AISI begin replication tests, half of the present controversy will be resolved.<br/>
**The claim of this book is not that “it will never open.” It is that opening and transferring capability are different things.**

### Objection 2: “This is merely Chinese propaganda.”

It is not.<br/>
Artificial Analysis measured an Intelligence Index of 57, placing K3 4th among 189 models.<br/>
Vals AI measured a Vals Index of 74.70%, placing it 2nd among 38 models.<br/>
Arena.ai ranked K3 first through blinded human preference.<br/>
**All are independent organizations without a stake in Moonshot.**

Facts are facts.<br/>
Underestimation distorts judgment just as surely as overestimation.

### Objection 3: “Proprietary is already finished.”

The data does not support it.<br/>
Anthropic’s run rate is $47 billion, and more than 1,000 customers spend over $1 million annually.<br/>
OpenAI earns $2 billion per month, with enterprise revenue above 40%.<br/>
An estimated 89% of enterprise LLM spending still flows to closed providers.

And above all, those who said the same thing in January 2025 **lost $600 billion**.<br/>
The Jevons paradox showed that the spread of open weights creates hardware demand rather than destroying it.

**What happens is not collapse. What closed-model companies sell changes from capability to operational assurance.**

## What Moved Was the Location of Scarcity

The central proposition of this book can now be stated once more.

**What moved was not ownership of the model. It was the location of scarcity.**

Intelligence is no longer scarce.<br/>
As Epoch AI measured, the distance from the frontier is three to four months. Wait a few months and comparable weights become broadly available.<br/>
So what is scarce now?

**Context that cannot be substituted by weights.**

Kimi K3 has 2.8 trillion parameters. It knows nothing about your company’s business processes.<br/>
Fable 5 has the world’s highest Intelligence Index. It knows nothing about what troubles your customers.<br/>
**Only what the model does not possess will remain scarce.**

## Redefining D&V

I have developed a methodology called *Depth & Velocity*.<br/>
In the age of Privileged Open, its two axes must be redefined.

**Redefining Depth.**<br/>
Depth once meant the discernment to select the smartest model.<br/>
Now Depth means **the proprietary context your organization places on top of publicly available weights**.<br/>
Primary information. The structure of work. Criteria for judgment. None of these are contained in the weights.<br/>
**The more models are democratized, the more valuable everything outside the model becomes.**

**Redefining Velocity.**<br/>
Velocity once meant the speed with which an organization adopted the latest API.<br/>
Now Velocity means **the speed with which it can design simultaneously for the inside and outside of review**.<br/>
Fable 5 stopped for three weeks. GPT-5.6 was delayed by 13 days. Kimi K3 did not stop for a single day.<br/>
**A design that bets on only one side is no longer viable.**

The 10:80:10 principle operates here as well.<br/>
The first 10%: deciding which inference runs where and what your organization retains as proprietary context.<br/>
The middle 80%: handled by the model, now at nearly the same quality whether open or closed.<br/>
The final 10%: asking who measured the number.<br/>
**That final 10% is precisely what this book has done.**

## What Will Become Certain Six Days Later

This book was written on July 18, 2026.<br/>
Six days later, three events were scheduled.

* **July 27**: Kimi K3’s weights are scheduled for release. Independent verification becomes possible for the first time
* **August 1**: The 60-day deadline under EO 14409. Thresholds for “covered frontier models” become concrete
* **August 2**: Enforcement authority for the EU AI Act’s GPAI obligations takes effect

**Within those six days, half of this book’s factual foundation will be updated.**

> **Addendum (July 28, 2026)**<br/>
> On July 27, the weights were released as promised. The license was disclosed at the same time, under the name "Kimi K3 License."<br/>
> The distribution format was MXFP4, with a reported file size of 1.56 TB. The recommendation of 64 accelerators has not changed.<br/>
> Details are recorded in the addenda to Chapters 3 and 4.<br/>
> August 1 (EO 14409) and August 2 (EU AI Act) had not yet arrived at the time of this addendum.

> **Addendum (December 5, 2026)**<br/>
> The August 1 criteria were reported to have been completed as a seven-page framework dated July 31. Its text, however, was withheld in full on October 30.<br/>
> On August 2, the EU AI Act's enforcement powers took effect. The recipients of the first requests for information have not been named.<br/>
> Details are in Addendum 2 to Chapter 7.

> **Addendum (December 27, 2026)**<br/>
> In December, the door to open weights moved in two directions.<br/>
> One step below the leader, the door became lighter. A model whose developer says it runs on eight H100s came within 6 points of the leader (Addendum 6 to Chapter 3).<br/>
> At the same time, more hands appeared in front of the door. Europe, too, drew a line in its license, and in the United States a bill was introduced to require identity registration for downloads (Addendum 6 to Chapter 4 and Addendum 4 to Chapter 8).<br/>
> **In the month the physical barrier came down one step below the top, the barriers of institutions and the state stepped forward.**

But one thing will not change:<br/>
**the discipline of continuing to ask, “Who measured it?”**

In this field, unverified numbers become assumptions without ever being verified.<br/>
Only those who can stand outside the chain—not as a [Vendor], [Interested Party], or [Reporter]—can escape it.

I wrote this book from that position.<br/>
I do not sell Kimi K3. I do not sell proprietary APIs.<br/>
No GEO tool or consulting contract is tied to this conclusion.<br/>
**That is why I can write this:**

**The frontier opened. But it did not become “open.”**<br/>
And in a world where both are true at once, the scarce resource is not the weights.<br/>
**It is your context—the context the weights do not possess.**

<br/>

---

## Related Projects

This book is part of the author’s open-source knowledge-repository ecosystem.

| Project | Overview | Link |
|---|---|---|
| **The Edge of Intelligence** | The age when AI runs on your device. This book shows how that proposition reverses at 2.8 trillion parameters | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence) |
| **The Silence of Intelligence** | A systematic account of Dario Amodei’s thinking; the second installment in a series dissecting industrial structures | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence) |
| **The Anatomy of Anthropic** | A comprehensive analysis of Anthropic’s strategy, products, research, and safety work | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic) |
| **The Growth Engine of Anthropic** | A structural analysis of Anthropic’s path to a $1 trillion valuation | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic) |
| **The Palantir Impact** | An analysis of Palantir Foundry’s ontology strategy; the first installment in the industrial-structure series | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy) |
| **Depth & Velocity** | A methodology for new-business development in the generative-AI era | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity) |
| **The 10:80:10 Principle** | The golden ratio of human–AI collaboration; an operating system for thought in the AI era | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle) |
| **The AI Strategist** | Defining the profession of the AI strategist | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist) |
| **A Trillion Dollars and a Firebomb** | A trillion dollars and a firebomb: the simultaneously accelerating realities of the AI era | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb) |
| **The Forward Deployed Shift** | Outcome implementation: where value resides in a world where FDEs show that “building” with AI is over | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift) |

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br/>
© 2026 Satoshi Yamauchi / Leading AI — Licensed under CC BY 4.0
