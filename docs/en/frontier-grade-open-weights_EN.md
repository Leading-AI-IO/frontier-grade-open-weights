# Frontier-Grade Open Weights — Have Frontier-Class Open-Weight Models Truly Opened Up?

> **"They matched the frontier. But no one can hold them."**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20Japanese-blue)](https://github.com/Leading-AI-IO/frontier-grade-open-weights)

![cover](../../assets/ogp_design.png)

<br/>

---

# Prologue: The Day Everyone Said It Had Opened

July 17, 2026, Beijing. The Chinese AI company Moonshot AI unveiled a new model, Kimi K3.

It had 2.8 trillion parameters. Among open-weight models, the kind whose trained parameters are released, it was the largest in the world. Reuters reported that its performance was “approaching Anthropic’s state-of-the-art model, Fable.”

The market gave its answer that same day. Open weights had reached the frontier. That one sentence shook assumptions worth hundreds of billions of dollars.

But that day, there was another fact.

**The weights had not been released.**

At that point, the independent evaluator Artificial Analysis labeled Kimi K3 “weights not publicly available.” Vals AI, another independent evaluator, went as far as listing its license type as “Proprietary — contact us to get access.” What Moonshot promised on its official blog was a plan: the full weights would be released on July 27.

On the day it was announced, the world’s largest open-weight model was not yet open.<br/>
This book begins in that ten-day gap.

## The World’s Largest Open-Weight Model Reached the Frontier

What really happened that day?

Artificial Analysis, an independent organization, measured Kimi K3’s Intelligence Index at 57. That put it 4th among 189 models, behind the likes of Claude Fable 5 (60) and GPT-5.6 Sol (59). K3 had drawn level with GPT-5.5 and Claude Opus 4.8.

At Vals AI, also independent, it scored 74.70% (±0.96) on the Vals Index, 2nd among 38 models. And in Arena.ai’s Frontend Code Arena, where people pick the better result blind, it passed Claude Fable 5 to take first place.

(Added on September 25, 2026)<br/>
The “57” and “4th” are the values Artificial Analysis’s model page showed as of July 18, 2026. The company has since revised its Intelligence Index and recalculated past values under the new version, so the same page now shows Kimi K3 (max) at **44** (see the addendum to Chapter 2).<br/>
The article it published on July 17 also puts Kimi K3 at “#3.” Why does that differ from the “4th” on the page this book consulted? The page as it stood then can no longer be checked, so the reason remains unknown.

Here, though, precision matters.

“Approaching Fable 5.” “Substantially outperforming Opus 4.8 and GPT-5.6 Sol.” Of all the claims flying around, independent organizations had measured only two things: the overall indices and the arena ranking.

The wins over Opus 4.8 and GPT-5.6 Sol came on coding benchmarks Moonshot ran itself, GPU-kernel optimization among them. And in its own technical blog, Moonshot wrote that in overall performance, K3 falls short of Claude Fable 5.<br/>
Some of what was reported as “surpassing” the frontier covered ground where the company itself had said it did not.

In one place, the line between self-reporting and independent measurement is even more glaring: the DeepSWE Leaderboard. K3 is listed there in third place, at 67.5%. The same page also states:

**Verified 0 / Self-reported 9**

Zero verified. All nine entries on the board are self-reported.

Why press the distinction this hard?<br/>
Because in the middle of a shock like this, numbers take on a life of their own. “A Chinese open model beat Claude.” It is an easy story to grasp, and an easy one to spread. But what independent measurement showed was “fourth overall” and “first in a specific domain.”

This book was not written to ride the excitement. It was written to understand how that excitement is built. That is why it wants to be accurate from the very first number.

And once you try to see accurately, a more important fact comes to the surface.

**The conventional wisdom that “open weights lag by six months” was already dead.**

According to the independent research organization Epoch AI, the capability gap between open and closed models averaged 3.5 months (seven ECI points) from January 2023 through October 2025. From January through May 28, 2026, it averaged four months (eight ECI points).

Kimi K3 was no mutation. It was where three years of steady closing had led.

But matching the frontier and reaching people’s hands are not the same thing. Here is what happened on July 17, 2026, on a single page.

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

Where independent measurement has reached, the picture is bright. Self-reporting and physical constraints stay in the dark. And every line meets at a single point.

On the day it was announced, the only practical way in to the world’s largest open-weight model was Moonshot’s API.

## What This Book Means by “Privileged Open”

Could you run the model that matched the frontier?

On its official blog, Moonshot recommends deploying it on a supernode of at least 64 accelerators, because inference becomes efficient only with a large high-bandwidth communication domain.

The weights are no ordinary size, either. Calculated from the total parameter count, 2.8 trillion parameters come to about 5.6 TB in BF16. In INT8 they are still about 2.8 TB, and in INT4 about 1.4 TB.

**Being able to download a model is not the same as being able to run it.**

For most users, the one realistic option left is a hosted API, which means paying Moonshot: $3 per million input tokens, $15 per million output tokens. An open-weight model is being sold as a paid API.

This book has a name for that condition: **Privileged Open**.

In the sense that the weights are released, it really is open. Yet the power to hold them, run them, and modify them stays concentrated in a few hands.<br/>
No one has a monopoly on it. Even so, not everyone can use it. The release is real; access is an illusion.

The term “open weight” already exists. Why give this another name?<br/>
Because as long as we talk in terms of “open or closed,” we will go on misreading what actually moved.

What moved was not ownership of the model. It was **where scarcity lies**.

Intelligence is no longer scarce. So what is scarce now?<br/>
Everything in this book is packed into that question.

| | “Openness” in the conventional narrative | Privileged Open (this book’s observation) |
|---|---|---|
| Release of weights | Release means anyone can obtain them | Release is scheduled; obtaining and running are separate issues |
| Execution environment | Runs locally | A supernode-class environment with 64 accelerators is recommended |
| Practical usage model | Self-hosting | Paying for a hosted API ($3/$15) |
| Verifiability | Anyone can reproduce it | Independent verification is impossible until the weights are released |
| License | Equivalent to open source | K3’s formal license text remains unconfirmed |
| Outcome | Democratization of intelligence | Reconcentration of intelligence |

*This table reflects observations as of July 18, 2026. The weights were released on July 27, and the license text (Kimi K3 License) was disclosed at the same time. What it takes to run the model has not changed. See the addenda to Chapters 3 and 4.*

(Added on October 18, 2026)<br/>
The right-hand column describes Kimi K3. Since then, GLM-5.3 (weights released August 27–28, 2026; 753B; GLM-5.3 License) and DeepSeek V4.1 Flash (released September 10, 2026; 552B; MIT License) have released their weights. There is no longer just one combination of license and size. See Addendum 3 to Chapter 3 and Addendum 3 to Chapter 4.

(Added on December 5, 2026)<br/>
Kimi K3.1 Pro (released November 4, 2026; 2.8T; 1.56TB; Kimi K3.1-Pro License) and Amazon Ergo (released December 1, 2026; 1.1T; 626GB; Amazon Ergo Open-Weights License) have released their weights too. See Addendum 5 to Chapter 3 and Addendum 5 to Chapter 4.

(Added on December 27, 2026)<br/>
Mistral 5 Flash (released December 17, 2026; 422B; about 258GB; Mistral 5 Ecosystem Open-Weight License) and GLM-5.4 (weights released December 23, 2026; 754B; about 780GB; GLM-5.4 License) have now joined them. See Addendum 6 to Chapter 3 and Addendum 6 to Chapter 4.

## Who This Book Is For—and Its Map

This book was written for three groups of people.

* First, **executives and AI strategy leaders being asked, “A Chinese open model has arrived. Should we change our strategy?”**<br/>
Some parts should change, and some need not. The data draws that line clearly.

* Second, **investors, business developers, and engineers who have staked capital or careers on where the AI-lab industry is heading**.<br/>
The data supports neither “proprietary will collapse” nor “nothing will change.”

* Third, **readers who want to grasp AI regulation and geopolitics as structures rather than headlines**.<br/>
The American frontier passes through a de facto review before release. And every review has an outside.

Chapter 1 pins down the fact that the distance narrowed and then held steady. Chapter 2 asks who measured it, and runs into the limits of measurement itself.<br/>
Why does a released model still not reach people’s hands? Chapter 3 finds the reason in the **wall of physics**, Chapter 4 in the **wall of institutions**.<br/>
Now that intelligence is no longer scarce, what are AI labs selling? Chapter 5 goes after the answer in primary revenue data. Chapter 6 shows that distillation, the most contested issue of all, is blocked by a **wall of evidence**.<br/>
Chapter 7 then steps outside the **wall of review**, and Chapter 8 arrives at the day openness became a language that crosses the **wall of nations**.

The walls spread from matter to discourse, from individuals to states. Yet at every layer, the same scene repeats.

**The frontier opened. But it did not become “open.”**

In a world where both are true at once, what is scarce, and who wins? Let us work it out step by step, from primary data and structure.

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

“Open weights have caught up with the frontier.” In July 2026, that sentence raced around the world.

But if they had caught up, how far behind had they been?

Most people will tell you six months. Open-weight models trail the proprietary frontier by about half a year; the industry repeats it like a catchphrase.<br/>
So who measured those six months?

## No One Knows Where the Conventional Wisdom Came From

I tried to trace the number to its source. It circulates widely, turns up in articles, and even underpins investment decisions. Yet however far I followed it, I never reached an independent study that had measured “six months” with a rigorous method.

There are, however, organizations that do measure the gap. And their number is not six months.

The independent research organization Epoch AI tracks the capability gap between open and closed models with its Epoch Capabilities Index (ECI). The figure it published on October 30, 2025 was this:

**From January 2023 through October 2025, the average lag was 3.5 months, with a seven-point ECI gap.**

In the May 29, 2026 update, it became this:

**From January 1 through May 28, 2026, the average lag was four months, with an eight-point ECI gap.**

Apply a stricter criterion and you get six months. The conventional figure, in other words, was the upper bound, the answer you reach by being as conservative as possible. The measurements themselves center on three to four months.

**The distance had closed long before Kimi K3 appeared.**

## Measure the Same Phenomenon, Get an Answer Twice as Large

The story does not end there. Change who does the measuring, and the answer doubles.

In its July 2026 Frontier AI Trends Report, the UK AI Security Institute (AISI) set two answers side by side. By Artificial Analysis’s Intelligence Index, four months. By METR’s time-horizon tasks, eight.

Both are independent organizations. Both take measurement seriously. And still, **the answer doubles depending on what you choose to call capability.**

Stanford HAI’s AI Index 2025 came at the gap from another angle. In Chatbot Arena, the difference between open and closed models shrank from 8.04% in January 2024 to 1.70% in February 2025. That is a gap in scores, not in time.

Three independent organizations, three metrics, three numbers. On direction alone, they agree. **The gap has shrunk from years to months.**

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

The distance did not close because K3 was special. In the first half of 2026, open-weight models claiming frontier-class performance were lining up one after another.

* **DeepSeek V4 Pro**: 1.6 trillion parameters / 49B active / one-million-token context (April 2026)
* **Meituan LongCat 2.0**: 1.6 trillion parameters / average 48B active / one-million-token context (June 30, 2026). The company officially announced that it had completed the whole pipeline, from training to inference, on a domestic computing cluster
* **MiniMax M3**: one-million-token context and native multimodality; calls itself “the first open-weight model with three frontier capabilities”
* **GLM-5.2**: 81.0 on Terminal-Bench 2.1 and 62.1 on SWE-bench Pro

At the head of that line stood Kimi K3, with 2.8 trillion parameters.

Its architecture, Stable LatentMoE, is sparse in the extreme: of 896 experts, only 16 are active. Out of 2.8 trillion total parameters, just 104B do the work at any moment, roughly 3.7%. Sparsity is how the design holds vast knowledge and still runs inference efficiently.

What about open weights from the United States?<br/>
OpenAI’s gpt-oss-120b comes under Apache 2.0, a genuinely permissive license. But it has 117B parameters (5.1B active) and an Artificial Analysis Intelligence Index of 24. Meta’s Llama 4 Maverick has 402B parameters, 17B active, a one-million-token context window, and an Index of 14.

Kimi K3 is at 57, Fable 5 at 60, GPT-5.6 Sol at 59. Set them side by side and the landscape is unmistakable.

**It is not that the United States has no open-weight models. It is that American open weights no longer play the lead at the frontier.**

## The Gap Narrowed—and Then Stabilized

Everything so far fits in one sentence.

**The distance between open and closed models narrowed over three years, then stabilized at a scale of several months.**

That Kimi K3 reached the frontier is no surprise. The real surprise is that **people had been arguing over the figure “six months” while no one knew the actual distance**. Once it was measured, it turned out to be shorter than everyone said.

But this is no place to stop.

Epoch AI, AISI, and Stanford HAI all measured independently. What about the numbers flying around for Kimi K3 itself? Who measured those?<br/>
The next chapter takes on that question.

## Addendum (September 25, 2026): The Gap as Described Before Congress

(Added on September 25, 2026)<br/>
In September 2026, Nathan Lambert of Interconnects briefed members and staff of the U.S. Congress on the state of open models. His prepared remarks have been published.

By Lambert’s estimate, Chinese open-weight models trail the closed U.S. frontier by **about 2–5 months**, and U.S. open-weight models by **about 6–9 months**. The gap is smallest where user demand is clear, as in agentic coding. In open-ended scientific tasks such as physics or biology, he says, it is larger.

This is one researcher’s estimate, not continuous measurement of the kind Epoch AI performs. Even so, it lines up with this chapter’s finding that the gap stabilized at a level of a few months.

And it throws light on something else.<br/>
**The open-weight models closest to the frontier are Chinese. The American ones sit several months further away.**

## Addendum 2 (October 19, 2026): U.S. Open Weights Have Rejoined the Line

(Added on October 19, 2026)<br/>
American open weights no longer play the lead at the frontier. When this chapter said so, the evidence was gpt-oss-120b at Index 24 and Llama 4 Maverick at Index 14, both July 2026 values on v4.1.

Three months later, on October 15, Meta published the weights of Muse Spark Open on Hugging Face. Its official blog bills the model as "the most capable US open-weight model to date." According to the official model card, it has 816B total parameters, 42B active, a one-million-token context window, and native multimodality.

Put them all back on the same ruler, Artificial Analysis Intelligence Index v4.3.2.

| | Developer | Intelligence Index (v4.3.2) |
|---|---|---|
| GLM-5.3 (max) | Z.ai (China) | 45 |
| Kimi K3 (max) | Moonshot AI (China) | 44 |
| **Muse Spark Open (Xhigh)** | **Meta (U.S.)** | **39** |
| DeepSeek V4.1 Flash (max) | DeepSeek (China) | 39 |
| gpt-oss-120b (High) | OpenAI (U.S.) | 12 |
| Llama 4 Maverick | Meta (U.S.) | 9 |

The two U.S. models this chapter relied on manage only 12 and 9 on the current version. Then came Muse Spark Open, at 39. Where gpt-oss-120b sits 33 points behind GLM-5.3, the highest Chinese score at 45, Muse Spark Open has closed to within **six points**.

On October 17, Lambert wrote that "in many ways, the gap between the best American and Chinese models has been reduced roughly by half." That is a researcher's assessment, not a measurement. The only facts claimed here are the figures in the table above.

The finding that the gap stabilized at a few months still stands. What changed is the other fact, that the American models were far behind.

**U.S. open weights still do not play the lead. But they have rejoined the line.**

Even so, matching in performance is not the same as reaching people's hands. What it takes to run Muse Spark Open is in Addendum 4 to Chapter 3, and the conditions for using it are in Addendum 4 to Chapter 4.

*The figure of 39 for Muse Spark Open also appears in Meta's official model card. The value used here was confirmed on Artificial Analysis's model page (accessed October 19, 2026). The current values for gpt-oss-120b and Llama 4 Maverick were confirmed on the same company's model pages on the same day. The values for GLM-5.3, Kimi K3, and DeepSeek V4.1 Flash are those in Addendum 3 to Chapter 3 (accessed October 18, 2026).*

## Addendum 3 (December 5, 2026): When the Ruler Changed, the Gap Changed

(Added on December 5, 2026)<br/>
Addendum 2 put the gap between the best U.S. and Chinese open-weight models at 6 points on Artificial Analysis Intelligence Index v4.3.2.

Then, on October 27, 2026, Artificial Analysis revised the Intelligence Index to v5 (the details are in Addendum 2 to Chapter 2). With that, the gap between the top closed model and the top open-weight model **"widened from 3 points to 12,"** as the company put it in its announcement.

What is more, Kimi K3.1 Pro, listed as the top open-weight model, had not yet released its weights. Among models already released, the highest were DeepSeek V4.1 Flash 1017 (max) and GLM-5.3 (max) at 32, a full 26 points behind the leader, Claude Opus 5.5 (58).

As displayed on December 5, 2026 (v5.0.2), the line-up looks like this.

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

The gap between the top closed model and the top open-weight model is **18 points**. The top U.S. open-weight model is no longer Muse Spark Open but Amazon Ergo, 9 points behind the top Chinese model. The "6 points" in Addendum 2, though, is a v4.3.2 value. It cannot be compared with the "9 points" on v5.0.2.

So has the finding that the gap stabilized at a few months collapsed?<br/>
This table cannot say either way. The chapter was talking about a distance measured in months. What v5 shows is a gap in points.

One fact remains all the same. The models had not changed. A change of ruler alone widened the gap between the leaders from 3 points to 12. "Measure the same phenomenon, get an answer twice as large," this chapter wrote. Under v5, it was not twice but four times.

On October 28, 2026, Lambert wrote that the previous version "was flattering the open weight models too strongly." In the same post, he also wrote that the idea of open models' demise "seems greatly exaggerated." Both are a researcher's assessments, not measurements.

**Did the gap narrow or widen? The answer depends on which ruler you choose.**<br/>
This book adopts neither answer. It adopts only numbers that carry a version and a date.

*The values in this addendum are those displayed on Artificial Analysis's leaderboard and model pages (accessed December 5, 2026). Kimi K3.1 Pro was shown at 46 at the v5 announcement (before its weights were released) and at 47 on the current v5.0.2. The Kimi K3 model page now displays its Intelligence Index as "N/A" on the current version.*

## Addendum 4 (December 27, 2026): The Gap in Points Widened, While the Models Behind the Leader Closed In

(Added on December 27, 2026)<br/>
Addendum 3 put the gap at 18 points as of December 5. In just three weeks, both the models and the ruler have moved.

On December 18, Artificial Analysis revised the Intelligence Index to v5.1 (the details are in Addendum 3 to Chapter 2). At the time of the announcement, the top open-weight model, Kimi K3.1 Pro, stood at 43, 19 points behind the overall leader. Claude Opus 5.6 has since taken over as the top closed model. As currently displayed (v5.1.1), the line-up is this.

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

The gap between the top closed model and the top open-weight model is now **22 points**. But the index version is not the one behind the 18 points in Addendum 3, so this cannot be written as "four points wider in three weeks."

The movement came below the leader. Four models whose weights were released in December now stand between 35 and 40, only three to eight points off the top open-weight model. The leader from outside China has changed too, from Amazon Ergo of the United States to Mistral 5 Flash of France.

### For Models You Can Keep at Hand, the Distance Was 11 Months

On December 22, 2026, Epoch AI published another distance. It took open-weight models under 40 billion parameters, small enough to fit on a laptop with 48GB of memory, and measured how many months they trail the frontier.

| What Epoch AI measured | Lag behind the frontier |
|---|---|
| The most capable open-weight models (published May 29, 2026) | 4 months on average |
| Open-weight models that fit on a laptop (published December 22, 2026) | 11.2 months on average (90% confidence interval: 9.8 to 12.2 months) |

And for the laptop-sized models, the distance keeps growing. By Epoch AI's calculation, a lag of 6.3 months in January 2024 had become 16.2 months by December 2026.

The gap stabilized at a level of a few months. That finding holds for the most capable open-weight models, and as Chapter 3 shows, those do not run on an individual's own machine.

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

Numbers about Kimi K3 are flying around the world. Terminal-Bench 2.1. GPQA-Diamond. DeepSWE. An advantage in GPU-kernel optimization.

Who measured them?

The answer is simple. **Mostly, Moonshot itself.**

## Five Categories Change the Landscape

This book sorts every number and claim into five categories.

| Category | Definition | Examples |
|---|---|---|
| **[Independent Primary]** | Academic papers, independent evaluators, public agencies, government documents | Epoch AI, Artificial Analysis, Vals AI, AISI, the text of executive orders |
| **[Interested Party]** | Announcements and self-reported benchmarks from the company being evaluated | Moonshot’s official blog, Anthropic’s official releases |
| **[Stakeholder]** | Communications from actors who benefit if the number is favorable | VC research, market estimates from organizations with portfolio exposure |
| **[Reporting]** | News organizations reporting from primary materials and interviews | Reuters, Tom’s Hardware |
| **[Discourse]** | Opinions and forecasts without primary data | Blogs, analyst essays |

Run Kimi K3 through this classification, and the landscape changes completely.

Only four points can be confirmed through **[Independent Primary]** sources.

* Artificial Analysis: Intelligence Index **57**, **4th of 189 models**; Fable 5 scored 60 and GPT-5.6 Sol scored 59
* Vals AI: Vals Index **74.70% (±0.96)**, **2nd of 38 models**
* Arena.ai (Frontend Code Arena): **1st place**, ahead of Fable 5
* Artificial Analysis / Vals AI: **weights unreleased / license shown as Proprietary**

Nearly everything else comes from an **[Interested Party]**.

* 2.8 trillion parameters, 104B active, 16 of 896 experts active, Kimi Delta Attention
* The claim that K3 outperformed Opus 4.8 and GPT-5.6 Sol on GPU-kernel optimization benchmarks
* The deployment recommendation of at least 64 accelerators
* The scheduled release of all weights on July 27
* API pricing of $3/$15, with cached input at $0.30

Nothing captures this better than the DeepSWE Leaderboard. K3 is listed in third place, at 67.5%. But the same page says:

**Verified 0 / Self-reported 9**

All nine entries are self-reported. Verified: zero. Being on a leaderboard is one thing; being verified is another.

## The Company Itself Says It Did Not Surpass the Frontier

Here, an intriguing reversal takes place.

Moonshot’s technical blog plays up its lead on internal benchmarks such as GPU-kernel optimization. In the same breath, it concedes that K3’s overall performance falls short of Claude Fable 5.

“K3 beat Fable 5.” The voices saying so most loudly are not Moonshot’s. **They belong to the media, and to the talk that spread from there.**

Independent measurements bear this out. The K3 that emerges from Artificial Analysis and Vals AI is one of the strongest open-weight models in the world, close to the frontier. It is not a model that has overtaken the frontier. Its first place in Frontend Code Arena is real, but that was on one specific task: building web interfaces.

**A win on one task was read as a reversal across the board.**<br/>
That was the greatest misreading of July 2026.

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

There is one more decisive fact.

An independent third party deploys K3’s complete weights in its own environment, then rigorously measures inference cost, effective VRAM consumption, and latency. In the research for this book, **I did not find a single report like that.**

The reason is simple: the weights had not yet been distributed. Until their release on July 27, independent verification at the hardware layer was physically impossible.

So every practical evaluation of K3 now in circulation rests on one of two things: Moonshot’s own reporting, or measurement through an API that Moonshot operates.

**Measuring through an API is not measuring the model. It is measuring the model mixed with the operations of whoever serves it.**

The difference is not trivial. Quantization settings, batching, routing, caching: outsiders have no way of knowing what goes on behind the API. Only with the weights in hand does it become a measurement of the model.

## Measurement Immaturity Is the Industry’s True Condition

Chapter 1 showed that evaluators measuring the same phenomenon can land on answers a factor of two apart. This chapter has shown that a place on a leaderboard does not mean anything has been verified. And the most basic verification of all, taking the weights and running them, is something no one has yet been able to do.

**This industry still has no means of accurately measuring what it has built.**

The numbers move all the same. Capital moves, strategy moves, the regulatory debate moves. Figures no one can verify harden into assumptions without ever being verified.

That is why every chapter from here on makes the classification explicit. Who measured it? Does that person gain if the number is large?<br/>
**To keep asking those two questions is the only honesty this field currently allows.**

The next chapter turns that honesty on the harshest fact of all. Suppose the weights are released on July 27. Can you run them?

## Addendum (September 25, 2026): The Ruler Was Rewritten

(Added on September 25, 2026)<br/>
This chapter gave Kimi K3’s Intelligence Index score as 57. Yet as of September 2026, the same Artificial Analysis page shows Kimi K3 (max) at **44**.

Kimi K3 did not get weaker. **The ruler was rewritten.**

Between July and September, Artificial Analysis revised its Intelligence Index no fewer than four times. On August 6, v4.1.1 replaced the grader models, and Kimi K3 went from 57 to 60. On September 4, v4.2 brought in work-like evaluations (AA-Briefcase, GDP.pdf) and dropped the saturated GPQA Diamond. On September 7, v4.3 moved Terminal-Bench from 2.1 to 4.0 and swapped τ³-Banking for AutomationBench-AA. After v4.3.2 on September 19, the score on display is 44. Along the way, the share of the index weighted on private question sets climbed from 20% in v4.1 to 45% in v4.3.

K3 was not the only one to fall. The top scores all came down together. Fable 5, at 60 in v4.1, stood at 50 in v4.3. GPT-5.6 Sol went from 59 to 47.

**57 and 44 cannot be compared. What can be compared is the gap within the same version.**<br/>
In v4.1, Kimi K3 trailed Fable 5 by 3 points. In the v4.3 series, it trails by 6. As the weight on private, work-like tasks grew, so did the gap.

On top of that, with each revision Artificial Analysis recalculates even its previously published values. The page this book consulted in July now shows 44, at the very same URL.

**What you see is not the number measured on that day. It is the number re-measured with today’s ruler.**<br/>
The Artificial Analysis values cited in this book, namely Kimi K3’s 57, gpt-oss-120b’s 24, Llama 4 Maverick’s 14, and the cost-per-task comparison, are all v4.1 values as of July 2026. The four-month lag that AISI calculated on this index also rests on the version in use at that time.

Same organization, same index name, new version: a different number.<br/>
**So when you cite a number, it is not enough to say who measured it. You must also say when, and under which version.**

## Addendum 2 (December 5, 2026): The Ruler Was Rewritten Once More

(Added on December 5, 2026)<br/>
Four revisions between July and September. The share of private test sets, up from 20% to 45%. That was Addendum 1.

On October 27, 2026, Artificial Analysis announced v5. **The ruler was rewritten once more.**

These were the changes.

* **Added**: FrontierCode 2.0 (Cognition's private real-world coding evaluation) and Terminal-Bench-Science (70 science tasks performed in a terminal)
* **Replaced**: Humanity's Last Exam with HLE-Diamond; CritPt with CritPt v2, a private 40-question set
* **Removed**: GDPval-AA v2.1, SciCode, AA-LCR v1.1
* **Weighting**: four areas—knowledge work, coding, science, and general—at 25% each
* **Private share**: about 60% of the index now uses private test sets or held-out answers

From 20% in v4.1 and 45% in v4.3, the private share had reached about 60%. The numbers for the same models moved again.

| | v4.3.2 (accessed October 18–19, 2026) | v5.0.2 (accessed December 5, 2026) |
|---|---|---|
| GLM-5.3 (max) | 45 | 32 |
| Muse Spark Open (Xhigh) | 39 | 25 |
| Kimi K3 (max) | 44 | **N/A** |

Open the Kimi K3 model page and you are told that the model is deprecated, and pointed to its successor, Kimi K3.1 Pro. The Intelligence Index field reads "N/A."

The 57 cited in the Prologue became 44 in September. Now the number itself is gone.<br/>
**Kimi K3, the starting point of this book, has no number on the current ruler.**

When v4.1 gave way to v4.3, the gap between Kimi K3 and Fable 5 widened from 3 points to 6 (Addendum 1). When v5 arrived, the gap between the top closed and top open-weight models widened from 3 points to 12, by the company's own announcement (Addendum 3 to Chapter 1). Within this book's records, the private share rose in two revisions, and both times the gap grew.

Whether one caused the other, this book has not established. The private share was not the only thing the company changed.

What can be said has not changed.<br/>
**When citing a number, state not only who measured it but when, and on which version.**<br/>
And when the version changes, some models stop being measured at all.

## Addendum 3 (December 27, 2026): Three Numbers Vanished from a Three-Week-Old Table

(Added on December 27, 2026)<br/>
The numbers in Addendum 2 were from v5.0.2. On December 18, 2026, just 52 days after announcing v5, Artificial Analysis announced v5.1.

These were the changes.

* **Replaced**: the physics evaluation, from CritPt v2 to FrontierPhysics
* **Upgraded**: AutomationBench-AA to 1.5, and GDP.pdf to v1.1
* **Weights**: the split among the four categories is unchanged. The evaluations that use private tests still add up to 60%

According to the company, scores fell by about 3 points on average. The models were the same. What changed was the test.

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

In Addendum 2, Kimi K3, the starting point of this book, lost its number. This time, three models from the December 5 tables lost theirs. For one of them, Muse Spark Open, little more than two months have passed since its weights were released.

Anyone choosing models for real work can take a lesson from this.<br/>
**A company that picked a model by its score may find, weeks later, that the score can no longer be looked up.**<br/>
To keep a record of why you chose it, the score is not enough. Keep the version and the date as well.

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

The term “open weight” carries a promise. Anyone can download the model and run it in their own environment.

That promise collapses in front of 2.8 trillion parameters.

## The Number 64

Moonshot’s official blog recommends deploying the model on **a supernode of at least 64 accelerators**, because inference efficiency benefits from a large high-bandwidth communication domain.

This is no luxury recommendation for people chasing peak performance. It is close to the practical minimum.<br/>
Moonshot had built in quantization, MXFP4 weights and MXFP8 activations, from the SFT stage onward. **Already compressed, the model still calls for 64.**

Work out the size of the weights from the total parameter count. In BF16, about 5.6 TB. In INT8, still about 2.8 TB. Pushed all the way to INT4, about 1.4 TB.<br/>
These are, of course, estimates based on the total Moonshot reported. The configuration you need depends on how the MoE experts are stored and which quantization the official implementation supports. One thing does not change.

**This is not something that runs on a single consumer GPU.**

Then, on July 27, 2026, the weights really were released. The format was MXFP4, the same quantization Moonshot had built in from the training stage. The reported file size was **1.56 TB**.

MXFP4 takes roughly 4.25 bits per parameter, block scales included. For 2.8 trillion parameters, that comes to about 1.49 TB. Allow for the embeddings and the vision encoder staying at higher precision, and 1.56 TB is just what the arithmetic predicts. It landed right above the 1.4 TB or so this chapter had estimated for INT4.

## Sparsity Does Not Reduce the Storage Requirement

There is one misconception to clear up here.

K3 puts only 16 of its 896 experts to work. Its active parameters come to 104B, a mere 3.7% or so of the total. Doesn’t that make it light? It is a natural thing to think.

But what sparsity cuts is **computation**, not the **memory footprint**. Which experts get called depends on the input, so all 896 have to be kept at hand. The computation is fast. The space it takes up is still 1.4–5.6 TB.

**Sparsity makes inference cheaper. It does not make entry cheaper.**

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

On March 1, 2026, I published a book called *The Edge of Intelligence*. At its core was this proposition:

**The marginal cost of on-device AI is zero.**

Next to AI that runs free on your own device, a $20 monthly subscription turns into a luxury you can do without. So consumers move to on-device AI and never go back. That is what I wrote.

For small models such as Nanbeige 4.1 3B, the proposition is true. For Kimi K3, it is false.

Marginal cost drops to zero only when you can put the weights in your own environment. If you can’t, Moonshot decides what it is. $3 per million input tokens, $15 per million output tokens: that is GPT-5.6 Terra territory, and it is not cheap.

**Open weights are not one single thing.**<br/>
They split into layers according to who can run them. The higher the layer, the greater the capability and the fewer who can reach it. What drew level with the frontier in July 2026 was the **highest layer**. The layer being democratized and the layer reaching the frontier are not the same.

If I wrote the proposition, I should be the one to break it. That, I believe, is the least one owes when writing from primary information.

## Where Is the “Cheap” Part?

Step back and look at prices as a whole, and another fact appears. Here is Artificial Analysis’s cost-per-task comparison for July 2026.

| Model | Cost per task | Classification |
|---|---:|---|
| Claude Fable 5 | **$2.75** | Proprietary |
| GPT-5.6 Sol | **$1.04** | Proprietary |
| **Kimi K3** | **$0.94** | Open weight (planned) |
| GLM-5.2 | **$0.47** | Open family |
| DeepSeek V4 Pro | **$0.04** | Open weight |
| Llama 4 Maverick | **$0.03** | Open family |

*The classification "open weights (planned)" reflects the state as of July 18, 2026. K3's weights were released on July 27.*

K3 costs roughly a third of what Fable 5 does. Against DeepSeek V4 Pro, though, it costs **23 times** as much.

“Open weight” does not mean “cheap.” **A frontier-class premium has emerged within open weights themselves.**

This is the economic face of Privileged Open. A company declares it will release the weights, and sells practical access to what they can do through a paid API. DeepSeek sells at $0.04. K3 sells at $0.94. Both go by the name “open weight.” One term is hiding a 23-fold difference in price.

## Even When the Weights Are Released, They Are Not Immediately Usable

The physical wall does not vanish the moment the weights come out. **It turns into time, and lives on after release.**

Until now, Chinese open-weight models followed a pattern. Once the RL run finished, the weights appeared within hours, a week at the latest. The ecosystem knew right away how to run them. Sometimes the patches for inference engines were ready days before the release.

With Kimi K3, that pattern probably won’t hold.

On Interconnects, Florian Brand put it plainly. Just loading the weights takes a full node of B300s. Getting the model to a state where it can be fine-tuned will demand serious engineering, and time.

Nathan Lambert recasts this as a question of the time gap. Closed labs get this optimization done behind the scenes before they announce anything. In doing so, **they manipulate the very interval that gets observed as a performance gap.** Open-weight advocates have long argued that the gap can only be measured from the moment a closed model becomes available.

Now the same dynamic has appeared on the open side. Between the release of the weights and the day they become usable, something like a month can open up. Kimi's inference API already cannot keep up with demand, and it is failing. The model has been published, and it is not spreading.

In practical terms, it comes down to this.

**The date of publication and the date of arrival are different dates.**

What sets the interval between them is neither license nor politics. It is whether you own the hardware to run the model. For an organization that can buy 64 accelerators, the interval is short. For one that cannot, it is, in effect, infinite.

## The Open Door—and Its Weight

On July 27, the weights may be released. The door will open. Everyone will be told to come in.

But what waits on the other side is 1.4–5.6 terabytes of mass, 64 accelerators, and the capital it takes to buy them.<br/>
**Release does not mean the distribution of capability.**

The wall of physics is not malice, and it is not a conspiracy. It is simply there. No one bars the way, and yet no one gets through. This is the first face of Privileged Open.

The next chapter looks at the second. Suppose the door does open. **No one yet knows on what terms they are allowed to enter.**

## Addendum (July 28, 2026): The Door Opened

This chapter was written on July 18, 2026. On July 27, Moonshot released the weights, as promised.

Which of the chapter's predictions held, and which did not? Here is the record.

### What held, 1: The size

The distribution format was MXFP4. The reported file size was **1.56 TB**.

The chapter had offered three estimates: about 5.6 TB in BF16, 2.8 TB in INT8, and 1.4 TB in INT4. The real figure landed right above the one for INT4. The quantization woven in from the training stage showed up directly in the size of the distribution.

### What held, 2: The number 64

Moonshot's recommended configuration did not change after the release. It is still a supernode of 64 or more accelerators with high-bandwidth interconnects.

**The weights were handed out, and the requirement to run them did not drop by a single bit.**

### What held, 3: Release date and arrival date are different dates

The download count on the official Hugging Face model page read **2,850**. That is the figure for the world's largest open-weight model, right after its release.

**The door opened. It has been passed through fewer than three thousand times.**

### What was not predicted

After the release, news reports began to contradict one another.

One technical outlet gave the download size as "approximately 594 GB" and the minimum configuration as "8× H100 80GB." But 594 GB works out to roughly 1.7 bits per parameter, which cannot be MXFP4. And eight H100s add up to 640 GB of memory. **1.56 TB of weights will not fit in the first place.**

No one was being negligent. Those without the hardware to run a model also lack any means of judging whether it will run.

Release date and arrival date are different dates, this chapter wrote. What came to light after the release was a fact one step before that.<br/>
**Those who cannot arrive will misreport even whether arrival is possible.**

*The download count is the value displayed on the official Hugging Face page (Downloads last month), retrieved the day after the weights were released. The aggregation window should be interpreted with care.*


## Addendum 2 (August 17, 2026): The Height of the Wall Is Not Proportional to Scale

This chapter discussed the physical wall on the premise of one scale: 2.8 trillion parameters. On August 14, 2026, data arrived that shook that premise.

### Equivalent Performance at One-Quarter the Scale

Z.ai announced GLM-5.3. Its official developer documentation positions the model's programming and agent capabilities as on par with Claude Fable 5.

The base model is the same as GLM-5.2's. Every improvement, Z.ai states explicitly, came from post-training. And GLM-5.2 is roughly 744B, **about a quarter of Kimi K3's 2.8 trillion parameters.**

This chapter called the number 64 close to a practical minimum. That judgment stands. Moonshot's recommended configuration has not moved since the weights came out.

But without saying so, the chapter had rested on another premise: that frontier-grade performance takes frontier-grade mass. That one now needs a qualification.

### Where Did the Physical Barrier Go?

What it takes to run GLM-5.3, however, cannot be verified for now. **The weights have not been published.**

As of August 17, 2026, Z.ai's official developer documentation lists the API as "coming soon," and the path to Hugging Face still reads "Coming Soon." There are no official checkpoint sizes by quantization format, and no minimum GPU configuration.

Only two things can be said about GLM-5.3 today: it is smaller, and its performance is self-reported as high. Whether the physical barrier has come down, no one can yet measure.

It is worth recalling the discipline carried over from Chapter 2. A self-reported benchmark is not an independent measurement. Every GLM-5.3 score was produced on Z.ai's own harness.

### Modality: The Variable That Went Unnoticed

There is another difference that is easy to miss. The official documentation gives GLM-5.3's input and output modalities as **Text / Text**. Kimi K3's official model card says **Text, Image**. It is natively multimodal.

Both go under the phrase "frontier-grade," yet they do not handle the same kinds of information. A comparison of scale alone will not show you that.

**What drew level at a quarter of the size did so on a single axis: text.**

*Z.ai has not published a parameter count specific to GLM-5.3. The only official statement is that it uses the same base model as GLM-5.2. Figures such as 743B, 744B, roughly 750B, and 753B are in circulation, but each derives from a different source within the GLM-5 family. The figure of roughly 744B used in this addendum is the published value for GLM-5.2.*

## Addendum 3 (October 18, 2026): The Height of the Wall Can Now Be Measured

(Added on October 18, 2026)<br/>
Only two things could be said about GLM-5.3, Addendum 2 wrote: that it is smaller, and that its performance is self-reported as high.

Both can now be measured.

### The Weights Came Out in Two Weeks

On August 27–28, 2026, Z.ai published the GLM-5.3 weights on Hugging Face.

The official model card puts the total at **753B** parameters. The 744B or so used in Addendum 2 was the published value for GLM-5.2, so this was the first time a figure specific to GLM-5.3 was confirmed. The distribution comes in 141 safetensors shards, and the repository totals **756 GB**. The tensor types are a mix of BF16, F8_E4M3, and F32.

Kimi K3: 2.8 trillion parameters, 1.56 TB in MXFP4. GLM-5.3: 753B parameters, 756 GB in mixed FP8.<br/>
**A quarter of the scale, and roughly half the storage you have to hold.**

The official model card, though, says nothing about a minimum GPU configuration. GLM-5.3 has no official recommendation to set beside Kimi K3's 64.

### On the Same Ruler, One Point Apart

The "self-reported" label, held in place by the discipline of Chapter 2, can now come off as well.

Artificial Analysis's Intelligence Index (v4.3.2) shows GLM-5.3 (max) at **45** and Kimi K3 (max) at **44**. Under independent measurement, a model a quarter of the size has drawn level with the largest open-weight model, **one point apart.**

The modality gap noted in Addendum 2 remains, however. Artificial Analysis's figure is a text metric, and GLM-5.3 still takes only text as input.

### A Third Data Point: DeepSeek V4.1 Flash

On September 10, 2026, DeepSeek published "DeepSeek-V4.1-Flash" on Hugging Face.

According to the official model card, it is a multimodal Mixture-of-Experts model with a 552B backbone. It activates 8B parameters per token during prefill and 16B during decode, has a one-million-token context, and comes under the MIT license. On October 17, its successor, "DeepSeek-V4.1-Flash-1017," followed under the same license.

On the same ruler, V4.1 Flash (max) scores **39**, short of both GLM-5.3's 45 and Kimi K3's 44. But set the three side by side and a trend appears.

| | Total parameters | Distribution size | Intelligence Index (v4.3.2) | License |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56 TB (MXFP4) | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756 GB (mixed FP8) | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | Unconfirmed | 39 | MIT |

Frontier-grade performance takes frontier-grade mass. Addendum 2 put a qualification on that premise, and independent measurement has now shown the qualification was right.

**The physical wall is not proportional to scale. But it has not disappeared, either.**<br/>
Neither 753B nor 552B is a number that runs locally.

*Regarding the total parameter count of DeepSeek-V4.1-Flash, the body of the official model card states "552B backbone parameters," while the card's metadata displays "763B params." The body separately lists "Engram conditional memory (196B parameters)." No official explanation of the difference was found. This addendum adopts the 552B figure from the body, which Artificial Analysis also displays. The distribution size is marked "Unconfirmed" in the table because an official total could not be confirmed at the time of writing.*

*Regarding the release date of the GLM-5.3 weights, the Hugging Face commit history shows the initial commit at August 27, 17:16 (display time zone unknown), titled "Initial commit 0828." Reporting (The New Stack, August 28, 2026) gives the release date as August 28. This addendum treats it as August 27–28. The statement attributed to Z.ai that it "conducted two additional weeks of comprehensive safety evaluations" is quoted by that report from an X post by a Z.ai staff member; this book has not directly verified the primary source.*

## Addendum 4 (October 19, 2026): The Party Itself Wrote That It Runs on a Desktop

(Added on October 19, 2026)<br/>
"Neither 753B nor 552B is a number that runs locally." So wrote Addendum 3 of GLM-5.3 and DeepSeek V4.1 Flash.

Yet on October 15, 2026, Meta wrote of an 816B model that it runs on a desktop.

### A Fourth Data Point: Muse Spark Open

The weights of Muse Spark Open are distributed on Hugging Face as 65 safetensors shards. The tensor types are BF16 and F32, and the total is **about 1.64 TB** (1,644,333,393,864 bytes). Another door has opened, close in weight to the "1.7 terabytes" in this chapter's title.

It has only about 30% of Kimi K3's total parameters. Even so, the distribution is larger than the 1.56 TB of Kimi K3, which shipped in MXFP4.<br/>
**Depending on the precision of the distribution, scale and file weight can trade places.**

| | Total parameters | Distribution size | Intelligence Index (v4.3.2) | License |
|---|---|---|---|---|
| Kimi K3 | 2.8T | 1.56 TB (MXFP4) | 44 | Kimi K3 License |
| GLM-5.3 | 753B | 756 GB (mixed FP8) | 45 | GLM-5.3 License |
| DeepSeek V4.1 Flash | 552B | Unconfirmed | 39 | MIT |
| **Muse Spark Open** | **816B** | **1.64 TB (BF16)** | **39** | **Muse Model License** |

### Execution Requirements Stated by the Party Itself

The official model card states the memory required as "at least 700GB of VRAM for NVFP4 and 2TB for BF16." Here the party itself has spelled out the counterpart of Kimi K3's 64.

Meta's official blog goes further. With two Apple M5 Ultra Mac Studios and MLX, it says, the model **runs on a desktop**, the first in its class to do so. Each Mac Studio has up to 512 GB of unified memory; join two, it explains, and they can be treated as one terabyte.

But the sums don't work out. The distributed BF16 weights come to about 1.64 TB, which does not fit in the one terabyte the two machines share. What would fit is the 700 GB class the model card gives for NVFP4. Yet the only weights distributed in this repository are BF16 and F32. **At what precision the model is loaded onto the two machines, the blog does not say.**

This book has not confirmed that the model runs on a desktop. It records the claim as a statement by the party itself. Addendum 3 said these were not numbers that run locally; the party has now written the opposite. That is where things stand.

**It has been written that the wall came down. But the conditions for getting over it have not yet been written.**

*Regarding the total parameter count of Muse Spark Open, the body of the official model card and Meta's official blog give 816B, while the Hugging Face metadata displays 822,036,529,664 (822B) (BF16 821,906,490,368; F32 130,039,296). No official explanation for the difference could be found. This addendum uses the body figure of 816B. The distribution size is the sum of the sizes of each safetensors file returned by the Hugging Face API (retrieved October 19, 2026).*

## Addendum 5 (December 5, 2026): The Weight of the Top Door Did Not Change

(Added on December 5, 2026)<br/>
Addendum 4 added Muse Spark Open as a fourth data point. Since then, a fifth and a sixth have published their weights.

### A Fifth Data Point: Kimi K3.1 Pro

On October 23, 2026, Moonshot AI launched Kimi K3.1 Pro in its own services and API. The weights followed on Hugging Face on November 4, as announced. Access is ungated, with no application required.

According to the official model card, it is post-trained from Kimi K3, with 2.8 trillion total parameters, 104B active, and a context window of about 1.05 million tokens.

By the values the Hugging Face API returns, the safetensors are split into 96 files totaling 1,561,293,160,568 bytes, **about 1.56TB**. That is the same as the 1.56TB of Kimi K3 recorded in Addendum 1.<br/>
**The weight of the top door did not change.**

From launch to the release of the weights took 12 days. For Kimi K3, it had been 10. "Release date and arrival date are different dates," said Addendum 1, and the successor model proved it again.

### A Sixth Data Point: Amazon Ergo

On December 1, 2026, Amazon released Amazon Ergo.

According to the official model card, it was developed by Amazon Frontier Model Research (FMR), with 1.1 trillion total parameters, 55B active, and a context window of 1 million tokens. It comes in three formats: MXFP4, MXFP8, and BF16. By the Hugging Face API's values, the MXFP4 repository is split into 65 files totaling 626,061,868,552 bytes, **about 626GB**.

| | Total parameters | Distribution size | Format | Intelligence Index (v5.0.2) |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8T | about 1.56TB | MXFP4 | 47 |
| Amazon Ergo | 1.1T | about 626GB | MXFP4 | 38 |
| Muse Spark Open | 816B | about 1.64TB | BF16 | 25 |
| GLM-5.3 | 753B | 756GB | BF16 / F8 | 32 |

Amazon Ergo's distribution is only about 40% the size of Kimi K3.1 Pro's. In the same MXFP4 format, it takes up 40% of the space and scores 38 against 47.

### The Physical Barrier Did Not Move at the Top

The height of the wall is not proportional to scale. Addendum 2 said so, and in Addendum 3 independent measurement backed it up. Now two more facts join them.

* The top open-weight model held first place at an unchanged 1.56TB
* One step below it, a U.S. model reached 38 at less than half the size

**The physical barrier did not come down at the top. It came down one step below.**

The official execution requirements of the two models could not be confirmed, only their distribution sizes. Being less than half the size does not mean a model fits on a single machine. That remains a separate question.

*The release date of the Kimi K3.1 Pro weights is based on Moonshot's announcement and reporting (AICoder, November 4, 2026). The first commit in the Hugging Face repository is dated November 2, 2026 (UTC), before the public release. The Amazon Ergo repository's creation time, per the Hugging Face API, is November 23, 2026 (UTC), also before the release date (December 1). All distribution sizes are the sums of safetensors sizes retrieved from the Hugging Face API on December 5, 2026.*

## Addendum 6 (December 27, 2026): One Step Down, the Door Became One-Sixth as Heavy

(Added on December 27, 2026)<br/>
The physical barrier did not come down at the top, but one step below. That was where Addendum 5 left things.

In December, three models released their weights at that lower step.

* **DeepSeek V4.1 Flash 1214** (December 14): 552B, with a distribution size of about 510GB
* **Mistral 5 Flash** (December 17, preview): 422B, with a distribution size of about 258GB
* **GLM-5.4** (December 23): 754B, with a distribution size of about 780GB

Set them beside the leader, Kimi K3.1 Pro.

| | Total parameters | Distribution size | Approximate memory needed to run (vLLM) | Intelligence Index (v5.1.1) |
|---|---|---|---|---|
| Kimi K3.1 Pro | 2.8T | about 1.56TB | 1,874GB | 43 |
| Amazon Ergo | 1.1T | about 626GB | 980GB | 35 |
| GLM-5.4 | 754B | about 780GB | 936GB | 37 |
| DeepSeek V4.1 Flash 1214 | 552B | about 510GB | 614GB | 40 |
| Mistral 5 Flash | 422B | about 258GB | 310GB | 37 |

Mistral 5 Flash's distribution is about one-sixth the size of Kimi K3.1 Pro's. The difference in score is 6 points.

### The Developer Wrote That Eight Accelerators Are Enough

For Kimi K3.1 Pro and Amazon Ergo, Addendum 5 could not confirm official execution requirements. This time the developer has put them in writing. Mistral's official model card lists the required hardware as follows.

> 8xH100, 4xH200, 2xB200 or 2xB300

This chapter began with Moonshot's recommendation of 64 or more accelerators. For Mistral 5 Flash, eight H100s will do, or two B200s.<br/>
Sixty-four was a recommended configuration and eight is a required one, so you cannot simply divide one by the other. Even so, the setting has changed.

**What used to take a section of a data center now takes a single server.**

### At the Same Weight, the Score Went Up

GLM-5.4's total parameter count is almost identical to that of its predecessor, GLM-5.3 (754B and 753B). Yet on the same version of the ruler (v5.0.2), where GLM-5.3 scored 32, GLM-5.4 scored 42. Z.ai attributes this to a structure that runs some of the layers twice (the Loop Transformer).

Z.ai also wrote that GLM-5.4 reaches intelligence "comparable to 2T-3T parameter models." This is a statement by a [party-to-the-claim]. In independent measurement, the 2.8T Kimi K3.1 Pro scored 43 and GLM-5.4 scored 37.

**That it came closer has been measured. That it drew level has not.**

### The Barrier Now Has Two Heights

* Reaching the leader (43) still means holding 1.56TB
* If 3 to 6 points below the leader is enough, 258 to 780GB will do

"Release does not mean the distribution of capability." For the leader, that line of this chapter still holds.<br/>
**One step down, though, the door has begun to open for companies that own a single server.**

Whether they may walk through it commercially is for the license to decide. That is the subject of Addendum 6 to the next chapter.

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

As of July 18, 2026, there was one thing about Kimi K3 that no one could confirm.

**On what terms are you allowed to use it?**

## In Independent Evaluators’ Registries, It Was Proprietary

The Kimi K3 page at Vals AI, an independent evaluator, read: “License type: Proprietary (contact us to get access).” Artificial Analysis displayed “weights not publicly available.”

Two days after its announcement, the world’s largest open-weight model was still proprietary in the databases of independent evaluators. There is no irony in that. Third parties watching the state of distribution from outside had simply recorded it accurately.

The order of independence needs to be clear. Moonshot’s announcement expressed an **intention** to make the model open. Vals AI and Artificial Analysis observed a **state**: not yet distributed.

**State is stronger than intention.**

## There Is Precedent, but No Text

In the research for this book, I could not find the full text of K3’s formal license. The redistribution conditions, any restriction on military use, any duty to publish modified versions: all of it remained unconfirmed.

The only text I found belonged to the previous generation. The Kimi K2 family uses a Modified MIT license. Commercial services with **more than 100 million monthly active users or more than $20 million in monthly revenue** must display “Kimi K2 / K2.5” in the user interface.

Some specialist media reported that K3 carries the same Modified MIT license. That is an inference from precedent, not confirmation from the text. K2 used Modified MIT, but that is no guarantee K3 does.

Why does this matter? Because the license directly determines how much power an open-weight model has to break an industry. Is commercial use free? Is redistribution free? Is military use restricted? Must modified versions be published?

**Depending on how those four combine, the same weights become an entirely different strategic asset.**

## “Open Weight” Is Not “Open Source”

It is time to pin down the words.

**Open source** means the blueprint of the software is public, and anyone can reproduce, modify, and redistribute it. **Open weight** means that **only** the files of trained parameters are public.

What Kimi K3 is scheduled to release is the latter. Not the training pipeline. Not the complete source code of the architecture. Not the training data itself.

There is no academic or technical consensus that this can be called “open source.” What is more, threshold clauses such as those in Modified MIT (100 million MAU or $20 million in monthly revenue) depart from the definition of the Open Source Initiative (OSI), which calls for unconditional redistribution and commercial use.

Meta is built the same way. The Llama 4 Community License has a ceiling of 700 million MAU. The genuinely permissive one is OpenAI’s gpt-oss-120b, under Apache 2.0. And its Intelligence Index is only 24.

**Permissiveness and capability are now inversely correlated.**<br/>
The model with the most open license is the furthest from the frontier. The open-weight model closest to the frontier has not even disclosed its license.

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

This book is being written on July 18, 2026. Just ahead, in the space of only six days, three things happen in succession.

* **July 27**: Moonshot’s promised release date for the full weights. Only then does independent third-party verification become possible
* **August 1**: The 60-day deadline under U.S. Executive Order 14409, when agencies including the NSA give concrete form to the criteria for “covered frontier models”
* **August 2**: **Enforcement authority takes effect** for the EU AI Act’s GPAI obligations

This book, in other words, is **describing the structure just before the structure is fixed.**

That is not a weakness. What will those six days settle, and what will they leave unsettled? The point is to put it into words now. Written afterward, it would be commentary. Written beforehand, it is a prediction that can be tested.

Here is the prediction.

**Even if the weights are released on July 27, Privileged Open will not go away.**

The 64-accelerator requirement will remain. So will the 1.4–5.6 TB of mass. If the license contains threshold clauses, the larger the commercial use, the more conditions it will carry. The only problem that goes away is not being able to verify. The problem of not being able to reach it stays.

## No One Locked the Door. Yet No One Can Enter

The wall of physics in Chapter 3, and the wall of institutions in this one. The two walls say the same thing from different angles.

**Openness is not a declaration or an intention. It is a state.**

For openness as a state, handing out the weights is not enough. It takes the resources to run them, the terms on which they may be used, and the materials to reproduce them. Right now, Kimi K3 has none of the four. All it has is a schedule.

The next chapter changes the point of view. Suppose everything were in place. The weights are out, the terms are clear, and someone can run the model.<br/>
**What, then, do AI labs sell to stay alive?**

## Addendum (July 28, 2026): The Text Existed

This chapter is titled "Release Without a License." As of July 18, 2026, the full text of K3's formal license could not be found.

On July 27, the text was published. **The title of this chapter no longer holds.**

### What held, 1: The threshold clauses were there

If the license contains threshold clauses, this chapter predicted, the larger the commercial use, the more conditions it will carry. The published text turned out to contain two thresholds.

* For businesses offering the model as **Model as a Service**, where total revenue including affiliates exceeds **$20 million** over twelve consecutive months, a separate agreement with Moonshot AI is required before commercial use
* For commercial products or services exceeding **100 million** monthly active users, or **$20 million** in monthly revenue, the UI must display "Kimi K3" prominently

These are the same levels as the K2 family (100M MAU / $20M monthly revenue). **The text was new. The thresholds had not moved.**

### What held, 2: It was not Modified MIT

Some specialist media had reported that K3 carried the same Modified MIT license. This chapter called that an inference from precedent, not confirmation from the text.

The published license is named the **Kimi K3 License**. The official Hugging Face model card states that both the code repository and the weights fall under it. It is not Modified MIT. It is built along similar lines to MIT, but the name and the conditions are its own.

The inference from precedent was wrong. This chapter had written "there is precedent, but no text" and declined to infer. That decision turned out to be right.

### What remained

Openness is not a declaration or an intention but a state. And openness as a state takes four things: distributed weights, the resources to run them, the terms on which they may be used, and the materials to reproduce them. That was how this chapter laid it out.

On July 27, **two** of the four arrived. The weights were distributed. The terms were stated. But it still takes 64 accelerators to run the model, and the training data and training code are still not public.

No one has locked the door. The terms are posted on it.<br/>
Even so, few can enter.


## Addendum 2 (August 17, 2026): Binding by Time, Without Issuing a Text

When Kimi K3's license text was published on July 27, this chapter's title, "Release Without a License," ceased to hold.

Three weeks later, **a case appeared that brought the title back to life, in a different sense.**

### What Was Released Was Not a Model but a Schedule

On August 14, 2026, Z.ai announced GLM-5.3. From that day, every GLM Coding Plan user could use it.

But the weights have not been published. No license text exists.

What Z.ai names as the condition for release is neither a text nor a date. It is **the completion of safety evaluation and hardening.**

The previous generation, GLM-5.2, was published under the MIT License, with no threshold clauses. Yet Z.ai has never once said that GLM-5.3 will carry the same license. What this chapter wrote in July applies again, word for word.<br/>
**There is precedent, but no text.**

### The Reason Changed

Kimi K3's weights were withheld for ten days. No reason was given.

GLM-5.3 is different. Z.ai has stated its reason plainly. According to the official documentation, GLM-5.3 scored 84.5% on CyberGym, and its ExploitBench score more than doubled, from 24.4% to 54.4%. Citing **dual-use risk**, the company chose a staged release. First, selected security partners evaluate the model in controlled settings. Broader API access and the weights come after that.

This is not the same as restricting use through a license. Kimi K3 published first, then bound its users with the text. GLM-5.3 is rationing the release itself by time, before any text is issued.

A threshold clause binds only large commercial users. Staging the release **makes every user wait equally.**

### The Second Form of Privileged Open

Distributed weights, the resources to run them, the terms on which they may be used, the materials to reproduce them. Of these four requirements for openness as a state, the number GLM-5.3 has in place as of August 17, 2026 is **zero.**

The weights are unpublished. The runtime requirements are unknown. The terms are undisclosed. Neither the training data nor the training code is out. All you can get is access through a paid plan.

Kimi K3 was "published, yet unreachable." GLM-5.3 is "announced as forthcoming, but not yet published." **The same word is pointing at two different states.**

And the reason Z.ai gave leads to the argument of Chapter 7. Holding back a release on grounds of safety is a form of review. The difference is that the reviewer is not a regulator. It is **the very party that built the model.**

*As of August 17, 2026, neither a license name nor license text has been published for GLM-5.3. Z.ai's official developer documentation contains no statement regarding the license. Some third-party sites present descriptions that presuppose an MIT License, but each is an inference from precedent within the GLM-5 family rather than a verification of GLM-5.3's text.*

*Regarding the timing of the weight release, descriptions stating "approximately two weeks after launch" circulate across multiple outlets and are attributed to the text of Z.ai's official blog post. At the time of writing this addendum, the official blog text could not be retrieved directly, and this point is therefore treated as reported information.*

## Addendum 3 (October 18, 2026): The Text Came Out. It Was Not MIT

(Added on October 18, 2026)<br/>
Z.ai has never once said that GLM-5.3 will carry the same license. So wrote Addendum 2.

On August 27–28, 2026, the text came out together with the weights. Its name is the "GLM-5.3 License." **It was not MIT.**<br/>
The release timing of "approximately two weeks after launch," which Addendum 2 had set aside as reported information, also turned out as reported.

### The Threshold Rose 500-Fold

The GLM-5.3 License permits use, copying, modification, distribution, sublicensing, and sale. It adds exactly one condition.

"Model as a Service" is the license's term for providing third parties with access to inference or fine-tuning that gives them meaningful control over inputs, parameters, or training data. Anyone who operates such a service, and **whose aggregate revenue, together with its affiliates, exceeds US$10 billion in any twelve consecutive months, must pass Z.AI's security review before commercial use.** Z.AI determines the scope and method of that review.

The Kimi K3 License asked for an individual agreement starting at US$20 million in annual revenue from a Model-as-a-Service business. The GLM-5.3 License's threshold is 500 times that. There is no MAU clause, and attribution goes no further than the ordinary copyright notice.

Fewer parties are bound. But they are bound in a different way. What the Kimi K3 text demanded was a contract. What the GLM-5.3 text demands is **a review by the very party that built the model.**

Addendum 2 described delaying release on safety grounds as review by the party itself. That review lived on after the release, inside the license text.<br/>
**The wall of time dissolved, and the review moved into the text.**

### Of the Four, What Is Now in Place

Of the four things openness as a state requires, GLM-5.3 had none on August 17. By October 18, this is where they stand.

* Distributed weights: **in place** (Hugging Face, 753B, 756 GB)
* Resources to run them: **now measurable.** No official minimum configuration is given
* Conditions of use: **in place** (GLM-5.3 License)
* Materials to reproduce: no release of training data could be confirmed

Published, with limited reach. GLM-5.3 has settled into the same state as Kimi K3. The second form took two weeks to return to the first.

### Release Without Restriction Also Exists

Over the same stretch, DeepSeek published V4.1 Flash (September 10) and V4.1-Flash-1017 (October 17) under the MIT License. No threshold clause. No review clause.

This chapter is called "Release Without a License." Its inverse, **release under a license without restriction**, came out of the same China within the same two months.

Here are the three side by side.

| | From announcement to confirmed text | Text | Threshold |
|---|---|---|---|
| Kimi K3 | 10 days (with the weights, July 27) | Kimi K3 License | MaaS revenue US$20M / 100M MAU |
| GLM-5.3 | About two weeks (with the weights, August 27–28) | GLM-5.3 License | MaaS aggregate revenue US$10B (security review) |
| DeepSeek V4.1 Flash | 0 days (with the weights, September 10) | MIT | None |

**"Chinese open weights" cannot be spoken of as one thing.**<br/>
Privileged Open is not an attribute of a country. It is an individual state, determined by license text and storage size.

The sentence this chapter wrote in July still holds after three cases. Openness is neither a declaration nor an intention, but a state.

*The text of the GLM-5.3 License was verified from the LICENSE file (4.26 kB) in the Hugging Face repository. This addendum's summary is limited to the revenue threshold (US$10 billion, twelve consecutive months), the party conducting the security review (Z.AI), and the definition of Model as a Service (which excludes embedded end-user features and simple request relaying). Conditions on redistribution and whether the text must be inherited by derivative models were not examined in this addendum.*

## Addendum 4 (October 19, 2026): A U.S. License Drew the Same Line as Kimi K3

(Added on October 19, 2026)<br/>
As an example of openness with a threshold, this chapter cited Meta's Llama 4 Community License, with its ceiling of 700 million MAU.

On October 15, 2026, Meta released Muse Spark Open together with a new license text, the "Muse Model License."<br/>
**The MAU clause is gone. In its place is a revenue line.**

### The Line Sits in the Same Place as Kimi K3's

Section 3 of the license defines "Model as a Service" as a business in which the licensee or any of its affiliates provides third parties with access to AI models via an API or similar interface, where the third party receives the models' outputs. If the licensee runs such a business **and the aggregate gross revenue of the licensee and its affiliates exceeds US$20 million during any consecutive twelve-month period,** it must notify Meta and enter into a separate written agreement before offering Muse Spark Open in that business.<br/>
The section does not apply to internal use, research, commercial activity that is not Model as a Service, or use as a component powering features of the licensee's own product.

Recall the Kimi K3 License, recorded in Addendum 1. A business offering the model as Model as a Service, with total revenue including affiliates above $20 million over twelve consecutive months, needs a separate agreement with Moonshot AI.

**The amount, the period, and the type of business covered are the same.** Next to the GLM-5.3 License threshold (US$10 billion), it is one five-hundredth.

This chapter had been following threshold clauses through the license texts of Chinese open weights. Now the license of the most capable U.S. open-weight model has drawn the same line as one of them. "Privileged Open is not an attribute of a country." That sentence from Addendum 3 has held for a U.S. license as well.

### Attribution and Derivatives Reach Further

The threshold sits in the same place, but the conditions reach further.

* **Attribution:** Any product or service that uses Muse Spark Open or its derivatives must prominently display "Built with Muse Spark Open" in its user interface, documentation, website, or settings menu. There is no scale threshold. The Kimi K3 License's attribution obligation applied only to products with more than 100 million MAU or more than $20 million in monthly revenue
* **Derivatives:** The license defines "Derivatives" as any AI model created, trained, modified (including fine-tuned), **distilled**, or otherwise improved using the Software **or any outputs or results thereof.** Meta claims no ownership of outputs, but a model built from them falls inside the license as a derivative
* **Usage policy:** The Usage Policy (Exhibit A) is incorporated into the license, and compliance with it is a condition

Distillation, the subject of Chapter 6, shows up here not as an accusation but as a defined term in a license.

### The Inverse Correlation Now Holds Only at the Top

This chapter's diagram drew an inverse correlation between permissiveness and capability. All of its values were July 2026 values on v4.1. On the current ruler (v4.3.2), the picture looks like this.

| | License | Threshold / conditions | Intelligence Index (v4.3.2) |
|---|---|---|---|
| gpt-oss-120b | Apache 2.0 | None | 12 |
| DeepSeek V4.1 Flash | MIT | None | 39 |
| Muse Spark Open | Muse Model License | MaaS revenue $20M (12 months) / attribution / usage policy | 39 |
| Kimi K3 | Kimi K3 License | MaaS revenue $20M (12 months) / attribution at 100M MAU or $20M monthly revenue | 44 |
| GLM-5.3 | GLM-5.3 License | MaaS aggregate revenue $10B (security review) | 45 |

The top two, 44 and 45, both carry threshold clauses. But at 39, an MIT license and a threshold license sit tied.

**The inverse correlation between permissiveness and capability now holds only at the top.**

### Of the Four, What Is Now in Place

* Distributed weights: **in place** (Hugging Face, about 1.64 TB in BF16)
* Resources to run them: **stated by the party itself** (two desktop machines; precision not stated; Addendum 4 to Chapter 3)
* Conditions of use: **in place** (Muse Model License)
* Materials to reproduce: not examined in this addendum

*A secondary commentary (Interconnects, October 17, 2026) described this threshold as "more than $20M per month across their entire business." The license text reads "exceeds twenty (20) million US dollars ... during any consecutive twelve (12) month period," and covers only Model as a Service businesses. Reading the period differently produces a twelvefold difference. This addendum uses the wording of the license text.*

## Addendum 5 (December 5, 2026): A Third License Joins the Line, and the Time Barrier Returns

(Added on December 5, 2026)<br/>
The Muse Model License drew its line at the same amount and over the same period as the Kimi K3 License. On that line, seen in Addendum 4, a third license now stands.

And the time barrier, which vanished once in Addendum 3, is back at two labs.

### The Kimi K3.1-Pro License: Word for Word the Same

The license for Kimi K3.1 Pro is named the "Kimi K3.1-Pro License." Set the two LICENSE files on Hugging Face side by side and, apart from the model name, **the text is word for word identical to the Kimi K3 License**.

The $20 million total-revenue line for Model as a Service (twelve consecutive months) is still there. So is the attribution requirement at 100 million monthly active users or $20 million in monthly revenue. Section 4 of both licenses exempts internal use and **use accessed through Moonshot AI's official products or certified inference partners** from both conditions.

### The Amazon Ergo Open-Weights License: A Third License on the Same Line

Section 3 of the Amazon Ergo license provides as follows. If the licensee or any of its affiliates operates a Model as a Service business, and **the aggregate gross revenue of the licensee and its affiliates exceeds $20 million during any consecutive twelve-month period**, the licensee must enter into a separate written agreement with Amazon before offering Ergo in that business. The section does not apply to internal use, research, commercial activity that is not part of a Model as a Service business, or use of the model to power features of the licensee's own product.

The amount, the period, and the type of business covered are the same as for Kimi K3 and Muse Spark Open. **One Chinese company and two U.S. companies have drawn the same line.**

There are differences, too.

* **Attribution**: within the text this addendum read, there is no requirement to display the model name
* **Prohibition**: Section 4 prohibits attempts to use Ergo to reverse engineer or reconstruct its training data
* **Acceptable use**: compliance with the Acceptable Use Policy (Exhibit A, dated December 1, 2026) is a condition

### The Time Barrier Has Returned

GLM-5.3 released its weights in about two weeks, and the second form returned to the first. That was the record in Addendum 3. Since then, two labs have sent flagship models out into the world without their weights.

* **GLM-5.4** (Z.ai; November 23, 2026): the official blog says, "We plan to open-source the model weights responsibly after completing necessary safety hardening." No date and no license are given. Artificial Analysis lists it as a **Proprietary model** at 42
* **MiniMax M4** (MiniMax; December 3, 2026): MiniMax calls it an open-weight flagship, but according to reporting, the weights will follow internal and third-party safety evaluations, and its GitHub repository contains neither weights nor a license. Artificial Analysis lists it as a **Proprietary model** at 47

MiniMax M4's 47 ties the top open-weight score, Kimi K3.1 Pro's 47. Yet only one of the two can be downloaded today.<br/>
**The scores are the same, and one is on record as "open," the other as "proprietary."**

"What was released was not a model but a schedule." What Addendum 2 wrote of GLM-5.3 applies to GLM-5.4 and MiniMax M4 as well. And this time, the schedule has no date.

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

The top two, 47 and 38, both carry licenses that draw the $20 million line. At 32, MIT and a threshold license are tied once again.

**The ruler changed. Addendum 4's conclusion did not.**

### Of the Four, What Is Now in Place

Here are the four conditions for Kimi K3.1 Pro and Amazon Ergo.

* Distribution of weights: **in place** (Kimi K3.1 Pro about 1.56TB / Amazon Ergo about 626GB; Addendum 5 to Chapter 3)
* Resources to run them: official requirements not confirmed in this addendum
* Conditions of use: **in place** (both license texts confirmed)
* Materials to reproduce: not examined in this addendum

GLM-5.4 and MiniMax M4 do not yet have a single one of the four.

*The comparison between the Kimi K3 License and the Kimi K3.1-Pro License was made on the LICENSE files in each Hugging Face repository (retrieved December 5, 2026), after normalizing whitespace and replacing the model names with the same string. The Amazon Ergo Open-Weights License was confirmed from LICENSE.md (6,391 characters) in the Amazon-FMR/Ergo repository on Hugging Face. The license defines "Amazon" as Amazon Media EU S.à r.l. for licensees in the EEA, Switzerland, or the United Kingdom, and Amazon.com Services LLC elsewhere. The statements about MiniMax M4's weights are based on multiple reports (December 3–4, 2026); this addendum did not directly confirm MiniMax's primary sources.*

## Addendum 6 (December 27, 2026): Four Hours After the First Commit, a Number in the License Fell to One-Tenth

(Added on December 27, 2026)<br/>
GLM-5.4 and MiniMax M4 had released neither weights nor a license. That was where Addendum 5 left them.

One of the two has now kept its promise.

### The GLM-5.4 License: $10 Billion Became $1 Billion

On December 23, 2026, 30 days after announcing the model, Z.ai released the GLM-5.4 weights on Hugging Face.

The license is named the "GLM-5.4 License." A company that operates a Model as a Service business, and whose total revenue, including affiliates, exceeds a set amount over twelve consecutive months, must pass Z.AI's security review before any commercial use. The mechanism is the same as in the GLM-5.3 License. What differed was the amount.

Follow the repository's history, and two versions of the text are still there.

| Time (December 23, 2026, UTC) | Threshold in the license |
|---|---|
| 11:21 (initial commit) | $10 billion |
| 15:32 (license updated) | **$1 billion** |

The first version carried the same $10 billion as the GLM-5.3 License. **About four hours later, it had been rewritten to one-tenth of that.**

Why? I found no explanation. Whether an error was corrected or the terms were changed is unknown.

This chapter began with Kimi K3, released without a license text. GLM-5.4 confronts us with the next problem.<br/>
**Even when there is a license, it can move. It is not enough to check that one exists. You have to check which day's license it is.**

### Mistral 5: A License That Does Not Ask How Much You Earn

The license for Mistral 5 Flash, released on December 17, is the "Mistral 5 Ecosystem Open-Weight License." It describes itself as a modified version of the MIT license.

Section 2 requires a separate commercial license with Mistral from any company to which either of these applies.

* It operates a Model as a Service business (**regardless of revenue**)
* Its total revenue, including affiliates, exceeds $1 billion over twelve consecutive months (**regardless of purpose**)

There are only two exceptions: temporary internal use for evaluation, and use through Mistral's official products. The Kimi K3 License exempted internal use from its conditions. Under the Mistral 5 license, a company with more than $1 billion in revenue needs an agreement even to use the model internally.

Europe has joined China and the United States in drawing the line. **Release with thresholds is no longer the practice of any particular country.**

### The Inverse Correlation Between Permissiveness and Capability Now Holds Only for the Leader

| | License | When a separate agreement or review is required | Intelligence Index (v5.1.1) |
|---|---|---|---|
| Kimi K3.1 Pro | Kimi K3.1-Pro License | MaaS with total revenue above $20M | 43 |
| **DeepSeek V4.1 Flash 1214** | **MIT** | **Never** | **40** |
| GLM-5.4 | GLM-5.4 License | MaaS with total revenue above $1B (security review) | 37 |
| Mistral 5 Flash | Mistral 5 Ecosystem Open-Weight License | All MaaS / any purpose with total revenue above $1B | 37 |
| Amazon Ergo | Amazon Ergo Open-Weights License | MaaS with total revenue above $20M | 35 |

*All revenue figures include affiliates and cover twelve consecutive months. MaaS stands for Model as a Service.*

In Addendum 5, the top two both drew the $20 million line. This time, second place went to a model under MIT, with no conditions at all. It scores higher than three models that carry them.

**"The more capable the model, the stricter the terms" now holds for only one model, the leader.** And its margin is just 3 points.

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
Kimi K3.2 Flash, announced on December 22, is no different. Moonshot writes that it will open the weights "in the coming weeks." There is no date and no license.

Artificial Analysis displays Kimi K3.2 Flash at 44 and MiniMax M4 at 43. The top open-weight model you can actually download today is at 43.

**Two models that match or exceed the leader have been promised as open, and still cannot be obtained.**

### Of the Four, What Is Now in Place

Here are the four conditions for GLM-5.4 and Mistral 5 Flash.

* Distribution of weights: **in place** (GLM-5.4 about 780GB / Mistral 5 Flash about 258GB)
* Resources to run them: for Mistral 5 Flash, **stated by the developer** (eight H100s). For GLM-5.4, no memory requirement stated by the developer could be confirmed
* Conditions of use: **in place** (both license texts confirmed)
* Materials to reproduce: not examined in this addendum

MiniMax M4 and Kimi K3.2 Flash still do not have a single one of the four.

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

The performance premium has collapsed. Open weights have closed to within a few months of the frontier. Inference prices, by Epoch AI’s estimate, keep falling at **9-fold to 900-fold per year, with a median of 50-fold**.

So are proprietary AI labs finished?

**The data does not support it.**

## $47 Billion Is Not Payment for Intelligence

Follow Anthropic’s official disclosures in order.

* **February 12, 2026**: Raised $30 billion in a Series G at a post-money valuation of $380 billion. **Run-rate revenue: $14 billion.** The company explicitly identified “enterprises and developers” as the main growth drivers
* **The same day**: **Claude Code alone reached a $2.5 billion run rate**, with **more than half coming from enterprise customers**
* **April 16, 2026**: Revenue rose from approximately $9 billion at the end of 2025 to **more than $30 billion**. The number of customers spending more than $1 million annually increased from over 500 to **more than 1,000**
* **May 28, 2026**: Raised $65 billion in a Series H at a post-money valuation of $965 billion. **Run-rate revenue surpassed $47 billion**

OpenAI revealed a similar structure on March 31, 2026. Monthly revenue of $2 billion. Nine hundred million weekly active users. More than 50 million subscribers. And **enterprise revenue above 40% of the total**. The company officially stated that it expects its enterprise business to draw level with its consumer business by the end of 2026.

All of these are [Interested Party] disclosures. They are not financial statements audited by a third party. Even so, there is at least one thing these primary sources make certain.

**The center of AI-lab revenue is no longer “access to the smartest model.”**

Enterprise deployment. Developer workflows. Cloud delivery. Sales and integration support. That is where the money comes from. Claude Code has grown into a $2.5-billion revenue pillar of its own, more than half of it from enterprise contracts. What is selling is not intelligence. It is **the machinery that embeds intelligence into work**.

## Enterprise Customers Still Choose Closed Models

According to a Menlo Ventures report dated December 9, 2025, enterprise LLM spending breaks down as **Anthropic 40%, OpenAI 27%, Google 21%, and open-source models 11%**.

Precision matters here. Menlo is a venture-capital firm, which makes it a [Stakeholder]. A market estimate from someone with money in AI companies must not be treated as independent primary evidence.

Still, the figure fits with what OpenAI and Anthropic have disclosed themselves. Enterprise revenue is growing, the number of large enterprise customers has doubled, and businesses are paying for Claude Code. Behind all that, **89% of enterprise spending goes to the closed side**. The picture holds together.

Why do they choose closed? Menlo’s report touches on that as well. In fields such as IT and data science, it says, reliability and deep integrations matter more than speed.

The premium may no longer rest on “it is the smartest.” In all likelihood, it now rests on “it is easy to deploy in-house, you can rely on it, and it stands up to an audit.”

## But the “Reliability Premium” Has Never Been Measured

Here, we have to stop.

“Reliability.” “Safety certification.” “Integration support.” On average, what percentage of a price difference do they justify? **In the research for this book, I found no independent study that had measured it directly.**

All we have are market estimates from [Stakeholders] and self-reporting by [Interested Parties]. The “reliability premium” is one of the most talked-about concepts in the industry, and one of the least measured.

The same goes for cause and effect. Inference prices have fallen; that is a fact (Epoch AI, [Independent Primary]). Competition has intensified; that is a fact too. But no study has independently established that the arrival of Kimi K3 or DeepSeek directly pushed down what OpenAI or Anthropic charges.

Prices fell. Competition is fierce. And **what contributed how much has yet to be worked out.** That is as far as anyone can go.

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

The whitest node in the diagram marks the spot where the evidence is thinnest.<br/>
**What this industry leans on most is what it has measured least.**

## Open—and Still Sold at a Premium

There is another intriguing crossover.

Kimi K3 sells at $3 for input and $15 for output, in the Claude Sonnet price range. DeepSeek V4 Pro sells at $0.435 for input and $0.87 for output, roughly one-seventh to one-seventeenth as much. Both go by the name open weight.

In the same week, Anthropic moved its highest-end model to usage-based pricing. **Proprietary is heading for the end of flat rates, and open weights are heading for paid APIs.** The two cross at a single point: price.

No one embodies this structure more openly than Europe’s Mistral. As of April 28, 2026, its official documentation lists Mistral Medium 3.5 as an **open-weight model under Modified MIT**. At the same time, the company runs proprietary APIs and Le Chat Enterprise.

It did not turn one way, from open to closed. **From the start, it was designed to hold both at once.**

K3’s price tells the same story. Openness is a means of winning mindshare; the revenue is collected in the hosting environment. There is no contradiction between giving away the weights and charging money.

## No Collapse—but the Product Changes

The conclusion of this chapter comes down to two negatives.

**“Proprietary will collapse.” The data does not support it.**<br/>
Anthropic’s run rate is $47 billion, with more than 1,000 customers spending over $1 million a year. OpenAI takes in $2 billion a month. And 89% of enterprise spending is still on the closed side (a [Stakeholder] estimate, but one that fits the primary disclosures).

**“Nothing will change.” The data supports that even less.**<br/>
Inference prices are falling at a median of 50-fold per year. Open weights have come to within four months of the frontier. And the companies themselves reveal that what they sell is not intelligence but integration and reliability.

What is coming is not collapse. **What closed models sell is shifting from capability to operational assurance.**

The next chapter steps into the biggest dispute surrounding that shift.<br/>
**Was the performance of the Chinese models stolen?**

## Addendum (December 27, 2026): The Toll Gate Was Written into the License

(Added on December 27, 2026)<br/>
A design that holds open and closed at the same time, from the start. This chapter’s example was Mistral. Give away the weights to spread the name, and collect the revenue on your own hosting: that is the structure.

The license for Mistral 5, released on December 17, 2026, had put that structure into words. Section 2 requires a separate commercial license from any business that provides the model to others, regardless of revenue. Section 3 exempts use through Mistral's official products from that condition.

Anyone can download the weights. But to make a business of selling them, there is no way around an agreement with Mistral.<br/>
**The weights are given away. The right to sell them is kept.**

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

How did Chinese open weights come within months of the frontier? One explanation now dominates.

**Because they stole it.**

## 24,000 Accounts and 16 Million Interactions

In 2026, Anthropic made an official accusation. DeepSeek, Moonshot, and MiniMax, it said, had used **approximately 24,000 fraudulent accounts** to conduct **more than 16 million interactions** and extract, or distill, Claude’s reasoning capabilities.

OpenAI had spoken up earlier. In January 2025, it told the *Financial Times* that it had seen evidence of DeepSeek using its outputs for training.

Anthropic backed its claim with technical indicators. Access through obfuscated routers. Large-scale extraction of chain-of-thought and of logic for getting around safety filters. And similarities in the outputs.

The implication is plain.<br/>
**The Chinese legend of a “frontier-class model built for a few million dollars” is, on this account, the product of free-riding on R&D that cost American companies tens of billions.**

## The Accusation Has Not Been Independently Verified

This is where the book’s classification earns its keep.

Anthropic’s claim is an [Interested Party] claim. The 24,000 and the 16 million were **worked out from Anthropic’s own logs and published by Anthropic itself**. In the research for this book, I found no record of a third party verifying them.

Something else matters even more. **I found no formal rebuttal from Moonshot, either.** Three independent lines of research all arrived at the same conclusion: there is no official refutation from the Chinese side based on technical data.

So this is where things stand.

* Accusers: claims exist, limited evidence has been released, [Interested Party]
* Accused parties: **silence**
* Independent verification: **none**

**This is not an established case. It is still a claim.**

## Even Epoch AI Has Not Measured It

There is one more decisive gap.

**How much of the performance gain does distillation explain?**

How much of what the Chinese models can do comes from their own architectural advances, such as extreme sparsity and Kimi Delta Attention? How much rests on extraction from American models? No study has ever separated the two in quantitative terms.

That is no small omission. Until someone does, the very premise of the policy debate over regulating open weights hangs in midair.

Nor has anyone independently audited the low-cost legend that “DeepSeek trained for $5.5 million.” What does it cost to train from scratch? There is no primary data anywhere that proves it objectively.

## If the Teacher Is Stronger, Does the Student Get Smarter?

The contribution has not been measured. In fact, the gap goes one level deeper.

**Why does distillation work in the first place? The mechanism itself has not been explained.**

On July 22, 2026, on Interconnects, Nathan Lambert and Florian Brand tackled the question head-on. What prompted them was Ben Thompson of Stratechery, one of the most widely read blogs in tech.

The more reinforcement learning (RL) becomes the center of training, Thompson argued, the more impactful distillation gets, not less. Perhaps, he suggested, the Chinese labs were using the strongest models, Fable 5 and GPT-5.6 among them, as graders during RL.

Lambert flatly rejects this, for reasons that are technical and concrete.

First, the scale is too great. Large RL runs involve millions to tens of millions of rollouts. By the figures Thinking Machines has published, its final RL run was in the range of twenty to forty million. Have the Fable 5 or GPT-5.6 API grade all that, and the cost becomes unrealistic. Those models are also comparatively slow, which makes them a time bottleneck. And after all that, there is no guarantee they would beat a grader you had tuned yourself.

Second, where distillation does its work is the **SFT (supervised fine-tuning) stage**. Extract reasoning tokens along with tool calls, and you have high-quality SFT data. It is also why a model will sometimes answer “I am Claude”: this is the stage where personality takes shape. But the core of capability is built during RL, and that is where the money and compute go.

The third reason is the decisive one.

**The proposition that the strongest model makes the best teacher has not been confirmed in the research literature.**

By Lambert’s account, many researchers have tested the same question again and again. None has found that the top-performing model in a domain is also the best teacher for it. The state-of-the-art open SFT dataset is in fact built on QwQ-32B, a reasoning model from an older generation. Generate data from GLM-5.2, run SFT on it, and the model does not simply improve. Why not? No one can explain.

Lambert goes further. Imagine a magical API that hands you reasoning traces from Claude or Gemini on demand. Fine-tune OLMo on them, and would it get smarter? He says he **does not know**. He calls it one of the wildest unanswered research questions in the field.

The weight of that admission deserves to be taken precisely. The speaker is a researcher who specializes in training open models and trains them himself. And he is saying not only that the effect of distillation cannot be quantified, but that **he cannot even assert that it works**.

Brand boils the argument down to a single refutation. If distillation alone explained Chinese performance, anyone could take the same data and catch up with GLM or Kimi K3. That is not what has happened.

The previous section noted that no study breaks down distillation’s contribution. The reality is more serious.<br/>
**It is not just that the contribution has gone unmeasured. There is not yet even a theory of what contributes what.**

And on top of that, policy is about to be built.

## The Position Reversed Within a Year

Follow Dario Amodei’s statements in order.

Ever since his testimony before the U.S. Senate in July 2023, Amodei has been widely described as warning consistently about the dangers of open-source AI. (In the research for this book, however, I could not verify the wording of that testimony in a primary source. All I found were multiple secondary references. **I will not assert it here.**)

What can be verified in a primary source is his 2026 essay, *The Adolescence of Technology*. There, he calls chip export controls a “great example … [that] mostly just work.” **Regulation works: that is his position.**

And in 2026, Anthropic went public about the distillation attacks and took its place among those calling for tougher regulation.

## The Critique of Regulatory Capture

Independent researchers have hit back hard.

On July 12, 2026, Nathan Lambert of *Interconnects* argued that banning open models would not bring safety; it would only hurt those acting in good faith. The distillation controversy, he wrote, is a **fake problem**, and what it really is is **Anthropic-led regulatory capture**.

Their case runs like this. Violating an API’s terms of service is a matter for the service. To use it as grounds for regulating open-weight models by law, as a whole, is nothing but political activity meant to crush cheap alternatives and protect the company’s own high-priced API revenue.

Has that critique been proven?

**It has not.**

In March 2024, OpenAI and Anthropic submitted formal comments to the NTIA. In them, both pointed to CBRN and cyberattack risks from open weights and called for rigorous safety testing. That much can be confirmed. What I did not find was primary evidence strong enough to declare it capture aimed at shutting out competitors: money flows, for example, or internal documents requesting drafts.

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

This book does not rule on which side is right. **The independent data that would allow a ruling does not exist.**

This is not a pose of neutrality. Quite the opposite: it is the strongest claim available.

On one side is a world-leading AI company, making an accusation on the strength of its own logs. On the other are independent researchers who doubt its motives. And in the middle lies **a gap no one has measured.**

Policy is about to be decided on top of that gap. On August 1, the American framework takes concrete form.<br/>
**An unproven accusation, still unproven, is becoming the basis of an institution.**

This is the third face of Privileged Open: the **wall of evidence**.

The next chapter looks at the institution itself.

## Addendum (September 25, 2026): An Estimate Has Appeared. A Measurement Has Not

(Added on September 25, 2026)<br/>
The effect of distillation cannot be quantified, and one cannot even say with certainty that it works. That is how this chapter reported Lambert’s view.

In September 2026, in a briefing prepared for the U.S. Congress, the same Lambert put an estimated number on its contribution. Suppose Anthropic and OpenAI blocked distillation completely, with know-your-customer (KYC) tools and the like. Even then, he estimates, the gap between the strongest U.S. models and Chinese open-weight models **would widen by only 1–2 months**. Distillation is most impactful in new domains, he adds, but it does not make a universally strong final model easy to create.

This does not overturn the chapter’s conclusion. What he offered is a researcher’s **estimate**, not an independent **measurement** that breaks down the contribution.

But the shape of the dispute has changed. The accusers insist that distillation is what holds up Chinese performance. The researcher who has examined distillation most deeply puts its contribution at **1–2 months**.

**The wall of evidence still stands. But a number estimating its height has now been placed before Congress.**

## Addendum 2 (December 5, 2026): More Accusers. Still No Verifiers

(Added on December 5, 2026)<br/>
The researcher who has examined distillation most deeply put its contribution at one to two months. That was Addendum 1.

In that same September, two documents had joined the accusing side.

### The Government Named Names

On September 8, 2026, the National Security Agency (NSA), the Cybersecurity and Infrastructure Security Agency (CISA), and the Federal Bureau of Investigation (FBI) issued joint advisory AA26-251A.

According to several summaries, the advisory names six companies: DeepSeek, Moonshot AI, Alibaba, MiniMax, StepFun, and Z.AI. Since at least late 2024, it asserts, they have conducted "industrial-scale" distillation against U.S. frontier models. It reportedly even recommends that providers serve degraded responses to suspected accounts without telling them.

This chapter has classified the accusers as [party-to-the-claim], the companies making the accusation.<br/>
**The accusers now include not only companies but a government.**

### An Accusation Different from "Distillation" Appeared

On September 10, 2026, Anthropic published its threat intelligence report, "Detecting and countering misuse of AI: September 2026." The distillation chapter lists operations by several Chinese labs. On Moonshot, it says this.

* Over a ten-day period, Moonshot relayed **almost 300,000** customer requests to Anthropic, the vast majority of them routed to Opus
* The relaying used a proxy network of **5,380 fraudulent accounts**, most of which appeared to be located in Singapore and Japan
* Distillation attacks attributable to Moonshot between May and July 2026 amounted to **over 23 million** exchanges

The report goes on to allege that Moonshot sent customer requests to Claude instead of processing them with Kimi, and showed Claude's responses to those customers. That is a different accusation from distillation in the narrow sense of collecting outputs to train on.<br/>
**"Kimi's answers were Claude's answers," it claims.**

By the same report's count, there were over 151 million exchanges by Alibaba from May to July, over 12.1 million by DeepSeek over 14 days in July, and over 3.4 million by Z.ai (Zhipu) over 17 days in June and July. February's accusation had been about 24,000 accounts and over 16 million exchanges. The scale has jumped by an order of magnitude.

### The Denials Came Without Data

According to reporting, Moonshot issued a statement on September 12. It called rumors that employees had been taken away "entirely fabricated" and said it had reported the matter to public security authorities. One analysis points out, however, that the statement did not address Anthropic's claims themselves.<br/>
VOA (December 3, 2026) reports that Moonshot told Chinese media that Kimi K3's improvements came from architecture changes, and denied that they came from distillation.

Let us check once more the four gaps noted at the end of this chapter.

* (1) A record of third-party verification of the accusations: **not found**
* (2) An official rebuttal based on technical data: denials have been reported, but **no data has been presented**
* (3) A quantitative breakdown of distillation's contribution to performance gains: **not found** (only the estimate in Addendum 1)
* (4) An independent audit of DeepSeek's training cost: not found

On November 20, the House Committee on Homeland Security and the House Select Committee on China issued a joint report recommending civil and criminal penalties for distillation proxy networks. The accusation is beginning to enter the language of legislation.

The accusations have multiplied. The accusers now include a government as well as companies.<br/>
**But no one has yet crossed the evidentiary wall.**

Here too, this book does not pass judgment.

*The description of AA26-251A is based on summaries by the Cloud Security Alliance and others. The CISA advisory page could not be retrieved from this book's research environment on December 5, 2026. What the advisory specifically says about Moonshot has not been confirmed against the primary source in this addendum. The figures from Anthropic's report were confirmed in the report's own text. Moonshot's September 12 statement is secondhand information via Chinese media reporting.*

## Addendum 3 (December 27, 2026): For the First Time, the Accusation Has a Procedure

(Added on December 27, 2026)<br/>
The accusation is beginning to enter the language of legislation, Addendum 2 wrote. In a little over a month, that language passed Congress.

The U.S. Senate on December 20, 2026, and the House on December 21 by a vote of 331 to 0, passed the Export Controls Modernization Act of 2026 (S. 6088). On December 27, President Trump said he would not sign it but would not stop it from becoming law. According to reporting, it is expected to become law without his signature on January 1, 2027.

As of this addendum, it is not yet law.

### The Procedure the Bill Sets Out

The bill gives distillation a name: "model extraction attack." It means drawing out the capabilities of a closed-source model without authorization and on an industrial scale. Training that follows the terms of service is set apart, as a legitimate research method.

If the bill becomes law, things proceed in this order.

| Deadline (from enactment) | What happens |
|---|---|
| Within 90 days | The President determines who has conducted model extraction attacks, and **which models were derived from them** |
| Within 210 days | The findings are reported to Congress |
| Within 210 days | The Commerce Department decides whether to add the entities to its export control list (the Entity List) |
| No deadline given | The Commerce Department compiles an "AI Model Extraction Attackers List" and publishes it on its website |

Companies are not all that will appear on the public list. **It will carry the names of models as well.**

### Can the Evidentiary Wall Be Crossed?

Who did the verifying? That is what this chapter has asked throughout. The bill answers half of the question.

**What moves forward.** Before listing anyone, the Commerce Department must notify the party, provide a summary of the evidence, and give it an opportunity to respond. The accused sees the evidence and answers it. Among all the accusations this book has recorded, not one has come with a procedure like that.

**What does not change.** The one making the determination is the U.S. government, which already named six companies in September. Those it must consult include the owners of the models that claim to have been harmed. Confidential information they submit cannot be disclosed without their permission.<br/>
**The side that made the accusation also makes the ruling. This is a procedure, not independent verification.**

Of the four gaps checked in Addendum 2, (1) third-party verification and (2) a rebuttal backed by data were again not found in this round of research.

If the list is published and summaries of the evidence are given, it may become possible for the first time to read what the accusations contain. This book will add to the record then. Until that day, it does not pass judgment.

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

On June 12, 2026, Claude Fable 5 went dark around the world. Cybersecurity concerns based on an Amazon report had triggered a U.S. government export-control directive.

It came back on June 30. Anthropic published “Redeploying Claude Fable 5” the next day, July 1.

**For about three weeks, the model regarded as the most capable in the world was gone from the market.**

Around the same time, OpenAI’s GPT-5.6 also saw its general release delayed, replaced by a preview for a limited set of partners the government had approved.

And Kimi K3 **has not been stopped for a single day.**

## Legally, No Review Exists

Let us read the legal text with care.

U.S. Executive Order 14409, signed on June 2, 2026, orders two things. Establish classified benchmarks **within 60 days** of its taking effect. And design a **voluntary framework**, one that includes government access up to **30 days before release**.

Yet the same executive order also states:

> **“Nothing … shall be construed to authorize … mandatory governmental licensing, preclearance, or permitting.”**

**Mandatory licensing is flatly ruled out.** On paper, no system exists that requires a model to pass government review before release.

And still, Fable 5 was down for three weeks. GPT-5.6 was postponed.

**What the law says and what happens in practice are two different things.**<br/>
This is the structure I have been calling “invisible review.” No one gives approval. No one is obliged to comply. **And yet it is not as though no one complies.**

## The Outside of Review Is Not Even Written into the Law

Here is the heart of the chapter.

EO 14409 does not explicitly exclude open weights. It can be read as covering the development, publication, release, and distribution of “new AI models, including frontier models.” On paper, then, open weights could fall within its range.

But can they actually be stopped?

**What the suspension of Fable 5 proved is that when a model runs through an API, the government can pull the kill switch.** Anthropic runs the model on its own servers. That is why it can be stopped.

Now suppose Kimi K3’s weights are released on July 27. In that instant, they are copied across the internet, countless times over. **They sit on no one’s server. No one can stop them.**

This is the decisive difference from semiconductors. Physical chips can be stopped at a port. **Weight files cross borders at the speed of light.**

How far can export controls contain the circulation of weight files? In the research for this book, I found no government or independent study that puts a number on it. The UK AI Security Institute (AISI) judges that safeguards can be removed from open models “quickly and cheaply.” **Whether distribution itself can be stopped, it does not assess.**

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

Banning open models does not bring safety; it only hurts the side acting in good faith. Here, Nathan Lambert’s proposition is borne out.

The only ones who can be stopped are those standing where they can be stopped. Anthropic was stopped. OpenAI postponed. **Those who cooperated fell behind.**

The structure is also producing a consequence no one intended. Countries and companies outside the U.S.–China sphere, wary of sanctions risk, are turning to **open weights that cannot be cut off from outside**. The three weeks without Fable 5 gave the idea of AI sovereignty the most persuasive argument it could have asked for.

“Could our core operations go down for three weeks because of another country’s government?” Right now, only open weights can answer “no.”

Then, in July 2026, the structure showed itself in an even more concrete form. The case was reported by Hugging Face.

The company had detected an agent attacking its systems and set out to analyze its behavior.<br/>
(Corrected on September 25, 2026)<br/>
**It turned to frontier models offered through commercial APIs: according to Hugging Face’s technical report, Claude Opus and Fable. But guardrails blocked most of the work.**<br/>
(The first edition read “GPT and Claude.” Hugging Face’s own reports name Anthropic’s Claude Opus and Fable; GPT is not named.)<br/>
The safety machinery had refused the very act of analyzing attack code.

In the end, they used GLM. It was less capable. But it was a model with no guardrails against this kind of defensive analysis.

**To defend itself, a U.S. company had no choice but to rely on an inferior model.**

Lambert presents this as the strongest argument against a ban. Suppose U.S. companies were forbidden to use Chinese open weights. The defenders would lose their means of improving, while attackers all over the world kept getting better. **Defense stands still, and only offense advances. One would be choosing that design of one’s own accord.** That, he argues, is when cyber risk becomes real.

He also sounds a warning about the form the regulation under discussion is taking. Dangle the possibility of legal action without laying out any clear legal pathway, and what you have is **in effect a “shadow ban.”** Because what is prohibited is never defined, companies shrink back on their own.

As Chapter 6 showed, distillation's contribution has never been measured, and even its mechanism remains unexplained. On top of that, an undefined prohibition has begun to bite in the field.

## Europe Does Not Open Unconditionally Either

The EU goes about it differently.

The EU AI Act’s obligations for general-purpose AI (GPAI) began to apply on August 2, 2025, and **enforcement authority takes effect on August 2, 2026.** European Commission guidelines state explicitly that open-source providers are exempt from certain obligations.

But **the exemption is not unconditional.** A model deemed to carry “systemic risk,” for instance because its training compute exceeds 10^25 FLOPs, loses it even if it is open source. Notification duties, compliance duties, and the enforcement framework all remain.

In the EU, “open, therefore free” does not hold. How a frontier-class open-weight model is treated depends on **the form of its license and the systemic-risk determination**.

## What Becomes Clear on August 1?

The 60-day deadline under EO 14409 arrives around August 1, 2026. That is when the thresholds for “covered frontier models,” drawn up by the NSA and other agencies, take concrete form.

But the process of setting them is classified, from the cyber-capability thresholds to the compute (FLOPs) used for the determination. **In the research for this book, I could not find the specific criteria.**

So there is only one way to put it.<br/>
**On August 1, an institutional watershed will be drawn across this industry. Where it will be drawn, no one yet knows.**

One thing can be said for certain. The United States did not impose an immediate, outright ban on open weights. But it did turn the wheel toward drawing frontier models into a national-security framework. That follows directly from the wording of the order.

Another thing cannot be said for certain: whether the framework after August will legally prohibit the general release of frontier-class open weights. The current framework rests on voluntary cooperation. **No legal or technical means of fully stopping physical diffusion has been established.**

The next chapter looks at what is happening outside it.<br/>
**On the same day Kimi K3 was announced, openness became the language of the state.**

## Addendum (September 25, 2026): The Primary Documents Existed

(Added on September 25, 2026)<br/>
In the note to this chapter’s references, this book said it could not locate a primary report from Hugging Face itself.

Those documents existed. Hugging Face had published an incident disclosure on July 16, 2026, and a technical timeline on July 27.

According to the disclosure, they first used frontier models behind commercial APIs to analyze the attack logs, and were blocked by the providers’ safety guardrails. The guardrails could not tell an incident responder from an attacker. So they ran the open-weight **GLM-5.2** on their own infrastructure and did the analysis there. Thanks to that, **no attacker data, and none of the credentials it referenced, left their environment.** They cite this as a second benefit.

The July 27 technical report brought two more facts to light.

First, the models they had reached for were **Claude Opus and Fable**, which refused a large part of the analysis.<br/>
Second, the attack had been carried out by **an agent driven by OpenAI models**, running in an internal OpenAI evaluation. For that evaluation, the production safety classifiers had been deliberately disabled to measure raw capability.

The picture that emerges is even sharper than Lambert’s proposition.<br/>
**A closed model with its safeguards removed attacked; closed models with safeguards refused to help defend; an open-weight model carried the defense.**

Lambert took up this case in his September 2026 briefing to Congress. Restrict access to strong Chinese open-weight models, he argued, and it is American businesses that will be set back. This was his evidence.

## Addendum 2 (December 5, 2026): The Outside of Review Was Settled—Behind Closed Doors

(Added on December 5, 2026)<br/>
On August 1, 2026, the 60-day deadline under EO 14409, the criteria for "covered frontier models" would take concrete form. So this chapter wrote.

The deadline has passed. **The framework was completed. But it was not published.**

### A Seven-Page Document

According to reporting, the framework was completed by the August 1 deadline and shown to companies. Axios reported that it defines a "covered frontier model" as closed-source, state-of-the-art, and posing national security risks. Reuters reported that administration advisers told companies they would not safety-test open weights. Both are [press] reports, not facts confirmed in the framework's text.

The advocacy group Protect Democracy sued for disclosure of the text under the Freedom of Information Act (FOIA). On October 30, the White House Office of the National Cyber Director (ONCD) identified about 60 pages of related records and withheld every one of them. According to reporting, they include the "Voluntary AI Framework for Covered Models," dated July 31, 2026, a document of just seven pages. The grounds cited for withholding included national security, the Cybersecurity Information Sharing Act, and confidential commercial information. The lawsuit continues.

"The outside of review is not even written into the law," this chapter wrote. If the reporting is correct, open weights were placed outside review.

**The document that drew that line runs seven pages, and not one page has been published.**

### Europe Began Enforcing

The European Commission's enforcement powers over the EU AI Act's GPAI obligations took effect on August 2, 2026. On August 29, the AI Office issued its first formal requests for information (RFIs).

The recipients, though, have not been named. Whether any open-weight providers are among them is unknown.

### What Was to Be Settled Six Days Later

As of July 18, 2026, the Epilogue listed three things "to be settled six days later."

The July 27 weight release was settled. The August 1 criteria were decided but not published. The August 2 enforcement powers took effect, but against whom they have been used has not been made public.

**Of the three, only one was settled in a form that can be checked from outside.**

*The content of ONCD's response (about 60 pages, withheld in full, the seven-page document dated July 31, the FOIA exemptions) is based on reporting (Captain Compliance, November 3, 2026, among others). This book has not directly reviewed the court record.*

## Addendum 3 (December 27, 2026): The Inside and the Outside of Review Appeared in the Same Complaint

(Added on December 27, 2026)<br/>
Not one page has been published of the seven-page document that placed open weights outside review. So wrote Addendum 2. As of December 27, this book's research had found neither publication of the text nor a court ruling.

Meanwhile, something else was moving. On December 16, 2026, the attorneys general of four states, Rhode Island, Kentucky, New Mexico, and New Hampshire, sued AI companies in federal court.

| Defendants | How they mainly release their models |
|---|---|
| OpenAI, Anthropic, Google, SpaceX | Mainly closed |
| Meta, Alibaba | Both closed and open-weight |
| DeepSeek, Moonshot AI, Z.ai | Open-weight |

What the states want is safety oversight by an independent body. According to reporting, they also seek a halt to the training and release of high-risk models until independent experts confirm that they are safe. OpenAI and Anthropic say they support stronger oversight but disagree with the claims in the suit.

Review applies only to closed models, and open weights sit outside it. That is what this chapter wrote. **This lawsuit does not distinguish between the inside and the outside.** If it succeeds, the place called "outside" will itself become smaller.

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

July 17, 2026. The same day Kimi K3 was announced.

At the opening ceremony of the World Artificial Intelligence Conference (WAIC) in Beijing, Xi Jinping gave a speech. It contained this passage:

> **“encourage open source, openness, collaboration and sharing”**

He made a promise in the same speech. Over the next five years, developing countries would be offered **5,000 opportunities for AI training and seminars**.

**It was the very same day.**<br/>
On the day the world’s largest open-weight model came out, openness became the language of the state.

## The Center of Gravity in the Developer Ecosystem Had Already Shifted

This is not about symbolism. There are numbers.

The **ATOM Report** (*The ATOM Report: Measuring the Open Language Model Ecosystem*), published on arXiv, tracks model downloads on Hugging Face. Here is its conclusion.

(Corrected on September 25, 2026)<br/>
**In late July 2025, downloads of Chinese models surpassed downloads of U.S. models.**<br/>
(The first edition read “August 2025.” In the ATOM Report’s charts, the month labeled “Aug 25” denotes cumulative downloads through July 31.)<br/>
By March 2026, the totals were **1.15 billion for China and 723 million for the United States**.

All of this was before Kimi K3 appeared. The center of gravity in the developer ecosystem had moved before frontier-class open weights ever arrived.

The order, in other words, is the reverse of what people assume. The world did not start using Chinese models because China had caught up with the frontier.<br/>
**The world was already building applications on Chinese models when a frontier-class one dropped in.**

## Why Open at All?

You spend an astronomical sum developing a model. Why give it away? There are several hypotheses.

* **Ecosystem dominance**: if developers worldwide build on Chinese models, China can shape the standard
* **Soft power**: standardizing AI infrastructure across the Global South
* **Circumventing U.S. regulation**: preserving influence through openness under chip embargoes
* **The inverse of semiconductor constraints**: maximizing the impact of efficiency gains developed under scarce compute
* **Mindshare acquisition**: openness as a loss leader, with revenue recovered through high-end APIs and sovereign-AI engagements

The U.S. think tanks RAND and CSET see a national strategy: get around U.S. export controls, and take hold of AI infrastructure standards and soft power in non-U.S.-aligned countries.

This calls for care. “China opens its models because it has no technological room to spare.” In the research for this book, I found no state document that directly supports that explanation. The explanation that it opens them on purpose, by contrast, has **primary political backing** in Xi Jinping’s speech.

Even so, individual companies have many reasons of their own: driving adoption, funneling users to an API, locking in developers, breaking into international markets. **It cannot be reduced to a single motive.** Nor did I find any primary source showing how far the state directly commands individual companies’ release decisions.

## The Capital Structure Cannot Be Traced Through Primary Sources

On Moonshot’s capital structure, there is a wide gulf between what the press says and what can be confirmed.

At the [Reporting] level, we hear of investments from Alibaba and Tencent, a valuation of roughly $30 billion, a new $2-billion fundraise, and a possible Hong Kong listing. Zhipu AI is reportedly already listed in Hong Kong, with a market capitalization of roughly $7.5 billion. MiniMax is listed there too.

But **in the research for this book, I found no primary documents or prospectuses from the companies themselves to back this up.** How much Chinese government strategic-fund money sits behind the private investments of Alibaba and Tencent, and how much sway does it have over decisions? No transparent financial evidence could be confirmed on that, either.

This is a serious gap. “Open weights as national strategy” is a compelling story. But **the primary data that would back it up at the financial level does not currently exist in public.**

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

There is another gap.

How widely are Chinese open weights actually deployed in the Global South? Usage shares by country, adoption counts in sovereign-AI projects: **in the research for this book, I found neither.**

What Xi Jinping promised in his speech was training places, not quantitative data on deployment. What the ATOM Report measured was downloads, not adoption in production.

**A download is an indicator of intent. Adoption is an indicator of outcome.**<br/>
Mix up the two, and we repeat at the geopolitical level the same misreading that Chapter 2 took apart.

## What the DeepSeek Shock Taught Us

Finally, one piece of counterevidence.

In January 2025, when DeepSeek announced it had trained a frontier-class model for a few million dollars, the market panicked. “Vast compute is no longer necessary.” **Nvidia lost roughly $600 billion in market value in a single day.**

What actually followed was the reverse.

The fall in token prices fully demonstrated the **Jevons paradox**. Because inference was cheap, agentic AI, which runs tens of thousands of loops behind a single task, spread explosively. Total data-center compute demand and electricity consumption swelled far beyond anything seen before.

**The spread of open weights did not destroy demand for hardware. It created it.**

The same thing is about to happen again. “Kimi K3 is here. Proprietary is finished.” The people who said as much in January 2025 lost $600 billion.

Safety calls for the same caution. According to the latest report from the independent evaluator METR, dated May 19, 2026, even current frontier models remain **far below human experts** in the ability of AI agents to slip human oversight and replicate autonomously, or to carry a severe cyberattack through to the end. At the same time, the capability curve is extremely steep, and evaluation bodies around the world remain on guard.

**Both the excitement and the fear are, for now, running ahead of the evidence.**

## Addendum (September 25, 2026): Adoption Metrics Have Begun to Appear

(Added on September 25, 2026)<br/>
What the ATOM Report measured was downloads, not adoption in production. So this chapter wrote.

In September 2026, in his briefing to the U.S. Congress, Nathan Lambert presented figures from the usage side, separate from downloads.

Take OpenRouter, an inference platform that lets users switch among many models. Its open-model volume grew from about 1 trillion tokens in a week of September 2025 to about 80 trillion a week. Over the same period, the share going to Chinese models rose from about 70% to over 80%. On OpenCode, an open-source coding agent, about 95% or more of inference volume runs on Chinese models. Research papers show the same trend. Among arXiv papers in the major machine-learning categories, the share mentioning Alibaba’s Qwen has reached about 30%, ahead of Meta’s Llama at about 21%.

Lambert himself, however, describes these figures as **approximations** of actual usage. They leave out inference platforms that do not disclose per-model breakdowns, such as Together AI and Fireworks AI. Private use inside companies is not counted either. And he says plainly that **there is no good data on how open models are used in countries other than the U.S. and China.**

Deployment data in the Global South: the gap this chapter pointed to has been confirmed, still a gap, by the very researcher who measures this field most closely.

**Adoption metrics have begun to appear inside the U.S. and China. Outside them, no one can yet see.**

## Addendum 2 (October 18, 2026): The Prospectus Is Still Not Visible

(Added on October 18, 2026)<br/>
This chapter placed Moonshot's "possible Hong Kong listing" at the [Reporting] level, because no primary document from the company itself could be found.

On September 3, 2026, Reuters reported that Moonshot had filed **confidentially** for a listing on the Hong Kong Stock Exchange. According to three people with knowledge of the plans, the target raise is about US$3 billion, and the valuation in an ongoing funding round is about US$50 billion. Moonshot had not replied to a request for comment. The Chinese outlet LatePost had broken the news earlier the same week.

In July, the valuation this chapter recorded as [Reporting] was about US$30 billion. The September reporting says US$50 billion. But **this chapter's judgment does not change.**

A confidential filing, as the name says, does not publish a prospectus. A primary document from the company itself appears only when the filing turns public and the prospectus is posted on the Hong Kong exchange's site. Until then, the valuation, the raise, and the Alibaba and Tencent stakes all remain [Reporting].

The primary data that would back up the story of "open weights as national strategy" at the financial level does not currently exist in public. So this chapter wrote.<br/>
**The place where that data will first appear has now been identified: the prospectus.**

When it is posted, one of this chapter's gaps will close. This book will add to the record then.

*The facts in this addendum are based on reporting by Reuters (September 3, 2026, Hong Kong; Laurie Chen, Kane Wu, and Yantoultra Ngui) and TechNode (same day). No announcement by Moonshot itself could be confirmed; TechNode reports that Moonshot said it had no comment on the market report and had no information to disclose at this time. In this addendum, the filing itself, the target raise, and the valuation are all treated as [Reporting].*

## Addendum 3 (December 5, 2026): The Language of the State Turned to What Comes Before and After the Weights

(Added on December 5, 2026)<br/>
Under the title "The Day Openness Became the Language of the State," this chapter told the story of openness from China's side.

In November 2026, the language of the state grew louder on the U.S. side too. But what it was aimed at was not the weights themselves.

### Controls on Compute

On November 19, 2026, a rule by the U.S. Commerce Department's Bureau of Industry and Security (BIS) took effect. It covers certain overseas data centers that remotely provide large amounts of advanced computing power to companies headquartered in China and other restricted jurisdictions. According to VOA (December 3), BIS guidance issued on December 1 requires some operators already providing such services to obtain permission by February 17, 2027, if they want to continue.

The effects are being reported as well. Reuters (November 26, via VOA) said that Zhipu's GLM-5.5, originally expected in November, was behind schedule and could slip to the first quarter of 2027 or later under the new rules. A person familiar with Moonshot's operations reportedly said that if the company lost all access to overseas computing power, the interval between its major releases could stretch from about six months to more than a year. Both are [press] reports.

### Exclusion from Procurement

On November 20, the House Committee on Homeland Security and the House Select Committee on China issued a joint investigative report. Among its twelve policy recommendations are these.

* Ban the use of PRC models in federal information systems by statute
* Bar PRC-developed open-weight models from federal contract deliverables and sensitive defense research
* Create a federal program to support trusted domestic open-weight models
* Impose civil and criminal penalties on distillation proxy networks

The report is not binding. Lawmakers reportedly plan to advance legislation in early 2027.

### Being Made in the U.S. Became a Selling Point

On December 1, Amazon released Amazon Ergo (Addendum 5 to Chapters 3 and 4). According to reporting, AWS CEO Matt Garman described it as a U.S.-built open-weight model. CNBC reported that it gives AWS customers a U.S.-made open-weight option as businesses weigh possible U.S. restrictions on the use of Chinese AI models.

China made openness the language of the state.<br/>
**In the United States, it is not openness itself but the nationality of the opened weights that is beginning to become the language of the state.**

### Adoption Indicators Still Point to China

According to Hugging Face's "State of Open Source" report of November 30 (updated December 3 to add Ergo), most of the most-liked open models now come from labs based in China, such as Qwen, Kimi, and DeepSeek. Derivatives built on Qwen reportedly number over 180,000.

No breakdown of downloads by country is given, however. As Addendum 1 noted, this too is not a measurement of adoption.

### The Prospectus Is Still Not Visible

Addendum 2 recorded Moonshot's confidential IPO filing as [press]. Here is what has been reported since.

* Bloomberg (October 6, via Yahoo Finance): Moonshot closed its final private round at a valuation of about $50 billion and is targeting a Hong Kong listing in the first quarter of 2027, considering raising up to $5 billion
* The Wall Street Journal (November 13, as relayed by multiple outlets): Moonshot has begun unwinding its offshore holding structure ahead of the listing

This book's research could not confirm the publication of a prospectus on the Hong Kong exchange. **Addendum 2's judgment does not change.** The place where the primary data will first appear is still the prospectus.

### Before the Weights, and After Them

Within this book's records, no measure has stopped the distributed weights themselves. What the state has begun to move is **compute**, which sits before the weights, and **procurement**, which sits after them.

**The state has begun adding new layers to the walls of Privileged Open.**

*The countries subject to the BIS rule and the locations of the covered data centers are not specified in the sources this addendum consulted. The House report's recommendations are based on a summary in reporting (CASRAI, November 21, 2026); the report's text was not directly reviewed in this addendum. All statements about Moonshot's IPO are [press].*

## Addendum 4 (December 27, 2026): The Hand of the State Reached for the Weights Themselves

(Added on December 27, 2026)<br/>
What the state had begun to move was compute, before the weights, and procurement, after them. No measure had stopped the distributed weights themselves. That was the record in Addendum 3.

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

S. 6088, passed by both chambers, contains provisions on compute as well as the distillation provisions covered in Addendum 3 to Chapter 6. When companies headquartered in countries of concern, among others, use controlled chips, a license is required even if the use is over a network, such as through a cloud service. The Commerce Department must issue final regulations within 60 days of enactment, and those regulations will set the scale at which the requirement applies.

What Addendum 3 recorded was a Commerce Department rule. **If the bill becomes law, the basis for licensing compute moves from an agency rule to a statute.**

The Chinese side is moving too. Moonshot wrote that Kimi K3.2 Flash, announced on December 22, has been optimized for chips including Huawei's Ascend 950DT and T-Head's Zhenwu M890. This is a statement by a [party-to-the-claim].

### The Door: Identity Registration to Download Weights

On December 9, 2026, Representatives Gottheimer (Democrat) and Moolenaar (Republican) introduced the TRACE Act (H.R. 11301) in the House. It covers models developed by companies in China and other countries that are above a size to be set by the Commerce Department or are designated by it, among others.

* **Those who download**: register their name, country, affiliation, and a verified email address and phone number
* **Those who upload**: individuals need a government ID; organizations need formation documents and verification of their beneficial owners
* **Records**: the date, time, IP address, and which model was transferred
* **Penalties**: up to $50,000 per violation for a distribution site

It does not stop at the original models. **Derivatives** made by fine-tuning, distilling, or quantizing them are covered as well. The sponsors' release names Hugging Face and GitHub as examples of the sites concerned. A site that serves users in the United States is covered even if it is based elsewhere.

The bill does not ban downloads. It also states that it does not authorize denying access to a user who has registered as required. Even so, if it became law, the meaning of open weights would change.

**Anyone could take the weights home without giving a name. That was a premise of open weights, and this bill puts its hand on it.**

For now, however, the bill has only been introduced. It has been referred to committee, and no vote has been held. The 119th Congress ends on January 3, 2027. If the bill is not enacted by then, it dies and would have to be reintroduced in the next Congress.

### The Prospectus Is Still Not Visible

On Moonshot's IPO, this book's research could not confirm the publication of a prospectus by December 27.<br/>
**Addendum 2's judgment does not change.**

### All Three Stages Are Now in View

As of Addendum 3, the hand of the state was reaching for what comes before and after the weights. December's bill filled in the middle that remained.

**The stage before has passed both chambers, the middle has been introduced, and the stage after has been recommended. They are at different points, but the state has begun to lay its hand on all three.**

This chapter wrote about the day openness became the language of the state. What is now being written in the United States is the language of attaching conditions to openness.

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

Eight chapters, eight walls.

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

The walls spread from matter to discourse, from individuals to states. Yet at every layer, the same scene repeated.

**The frontier opened. But it did not become “open.”**

## Three Anticipated Objections

### Objection 1: “Once the weights are released on July 27, Privileged Open will disappear.”

It will not.

Even with the weights handed out, the 64-accelerator requirement remains. So does the 1.4–5.6 TB of mass. If the license contains threshold clauses, the larger the commercial use, the more conditions it will carry. **The problem that goes away is not being able to verify. The problem of not being able to reach it stays.**

If anything, the debate gets sharper after July 27. Once Artificial Analysis, Vals AI, METR, and AISI begin their replication tests, half of the present controversy will be settled. This book is not saying that it will never open. **It is saying that opening something and putting it in people’s hands are different things.**

### Objection 2: “This is merely Chinese propaganda.”

It is not.

Artificial Analysis measured an Intelligence Index of 57, 4th among 189 models. Vals AI measured a Vals Index of 74.70%, 2nd among 38. At Arena.ai, people choosing blind put K3 in first place. **All three are independent organizations with no stake in Moonshot.**

Facts are facts. Underestimating distorts judgment every bit as much as overestimating.

### Objection 3: “Proprietary is already finished.”

The data does not support it.

Anthropic’s run rate is $47 billion, and more than 1,000 customers spend over $1 million a year. OpenAI takes in $2 billion a month, with enterprise revenue above 40%. And 89% of enterprise LLM spending is still on the closed side.

Above all, the people who said the same thing in January 2025 **lost $600 billion.** What the Jevons paradox showed is that the spread of open weights does not destroy demand for hardware. It creates it.

**What is coming is not collapse. What closed models sell is shifting from capability to operational assurance.**

## What Moved Was the Location of Scarcity

Let us return, one last time, to the heart of this book.

**What moved was not ownership of the model. It was where scarcity lies.**

Intelligence is no longer scarce. As Epoch AI measured, the distance to the frontier is three to four months. Wait a few months more, and anyone can get hold of comparable weights.

So what is scarce now?

**Context, which no weights can stand in for.**

Kimi K3 has 2.8 trillion parameters. It does not know a single thing about your company’s business processes. Fable 5 has the highest Intelligence Index in the world. It does not know a single thing about what troubles your customers.

**Only what the model does not have will be scarce from here on.**

## Redefining D&V

I have been writing about a methodology called *Depth & Velocity*. In the age of Privileged Open, its two axes need new definitions.

**Redefining Depth.**<br/>
Depth used to mean an eye for picking the smartest model. Now it means **the context unique to your company, placed on top of publicly available weights**. Primary information. The structure of the work. The criteria for judgment. None of it is in the weights. The more models are democratized, the more what is not in them is worth.

**Redefining Velocity.**<br/>
Velocity used to mean how fast you could keep up with the latest API. Now it means **how fast you can design for the inside and the outside of review at the same time**. Fable 5 was down for three weeks. GPT-5.6 was 13 days late. Kimi K3 did not stop for a single day. A design that bets on only one side no longer works.

And the 10:80:10 principle is at work here, too.

The first 10% is judgment: which inference to run where, and what to keep as your own context. The middle 80% is the model’s job, and whether it is open or closed, the quality is now almost the same. The last 10% is judgment again: asking who measured the number.

**What this book has been doing is precisely that last 10%.**

## What Will Become Certain Six Days Later

This book was written on July 18, 2026. In the six-day span ahead, three things happen in succession.

* **July 27**: Kimi K3’s weights are scheduled for release. Independent verification becomes possible for the first time
* **August 1**: The 60-day deadline under EO 14409. Thresholds for “covered frontier models” become concrete
* **August 2**: Enforcement authority for the EU AI Act’s GPAI obligations takes effect

**In those six days, half of this book’s factual foundation will be updated.**

> **Addendum (July 28, 2026)**<br/>
> On July 27, the weights were released as promised. The license was disclosed at the same time, under the name "Kimi K3 License."<br/>
> The distribution format was MXFP4, with a reported file size of 1.56 TB. The recommendation of 64 accelerators has not changed.<br/>
> Details are in the addenda to Chapters 3 and 4.<br/>
> At the time of this addendum, August 1 (EO 14409) and August 2 (EU AI Act) are still to come.

> **Addendum (December 5, 2026)**<br/>
> The August 1 criteria were reported to have been completed as a seven-page framework dated July 31. Its text, however, was withheld in full on October 30.<br/>
> On August 2, the EU AI Act's enforcement powers took effect. Who received the first requests for information has not been made public.<br/>
> Details are in Addendum 2 to Chapter 7.

> **Addendum (December 27, 2026)**<br/>
> In December, the door to open weights moved in two directions.<br/>
> One step below the leader, the door became lighter. A model whose developer says it runs on eight H100s came within 6 points of the leader (Addendum 6 to Chapter 3).<br/>
> At the same time, more hands appeared in front of the door. Europe, too, drew a line in its license, and in the United States a bill was introduced to require identity registration for downloads (Addendum 6 to Chapter 4 and Addendum 4 to Chapter 8).<br/>
> **In the month the physical barrier came down one step below the top, the barriers of institutions and the state stepped forward.**

But one thing will not be updated.<br/>
**The habit of asking, again and again, “Who measured it?”**

In this field today, unverified numbers harden into assumptions without ever being verified. Only those who can stand somewhere other than [Vendor], [Interested Party], or [Reporter] can step outside that chain.

I wrote this book standing there. I am not in the business of selling Kimi K3. I am not in the business of selling proprietary APIs. No GEO tool and no consulting contract is tied to this conclusion.

**That is why I can write this.**

**The frontier opened. But it did not become “open.”**<br/>
And in a world where both are true at once, what is scarce is not the weights.

**It is your context, which the weights do not have.**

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
