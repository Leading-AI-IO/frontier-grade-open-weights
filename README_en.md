# Frontier-Grade Open Weights

**They Matched the Frontier. But No One Can Hold Them.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--28-brightgreen)](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases)

<p align="left">
  <img src="./assets/ogp_design.png" width="90%">
</p>

*Read this in other languages: [日本語](README.md)*

---

> **Definition**
>
> **This book** is a structural analysis by Satoshi Yamauchi (山内怜史), AI
> Strategist, examining Moonshot AI's July 2026 release of Kimi K3 (2.8T
> parameters, the largest open-weight model to date), which independent
> evaluators listed as "weights not publicly available" and "License:
> Proprietary" on announcement day. The book coins the term "Privileged
> Open" for a state where weights are nominally open but physical, legal,
> evidentiary, and regulatory barriers prevent real access. As stated in
> the closing chapter: "What moved was not the ownership of the model. It
> was the location of scarcity."
>
> *Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 Overview

On July 17, 2026, China's Moonshot AI announced Kimi K3, a 2.8-trillion-parameter model. Independent evaluations placed it close to the world's frontier models, and it ranked first in frontend coding. The market interpreted the announcement as the moment open weights reached the frontier. Yet at the time of the announcement, the weights had not been released.

**This book was written during those ten days before release.** The weights were published as promised on July 27, 2026, in MXFP4 format (1.56 TB), and the license (Kimi K3 License) was disclosed at the same time. All three of the book's predictions held: the weight size, the persistence of the 64-accelerator requirement, and the presence of threshold clauses. The retrospective verification is recorded in the addenda to Chapters 3 and 4.

This book is not about a simple contest between open and closed models. Even when the weights are published, only a limited set of actors can store 2.8 trillion parameters, run them across 64 or more accelerators, independently evaluate the model, and deploy it commercially. **It is published, yet inaccessible.** This book names that condition **“Privileged Open.”**

Drawing on primary sources and independent data, the book examines the capability gap between open-weight and closed models; the boundary between self-reported benchmarks and independent measurement; the physical, institutional, evidentiary, and regulatory barriers surrounding frontier-scale models; the revenue structure of AI labs; the unverified allegations surrounding distillation; AI policy in the United States, China, and Europe; and the developer ecosystem shifting toward Chinese open models.

Its central thesis is simple: **what moved was not model ownership, but the location of scarcity.** As intelligence becomes commoditized, proprietary business context, first-hand information, operational capability, and the judgment required to verify claims become more valuable. This open-source book asks what remains scarce—and who wins—in a world where the frontier has opened without becoming truly “open.”

**Addendum (August 17, 2026): The premise of scale now requires qualification.** 
On August 14, 2026, Z.ai announced GLM-5.3. Official developer documentation positions the model's programming and agentic capabilities as "on par with Claude Fable 5." Its base model is identical to GLM-5.2, at roughly 744B parameters — **about one quarter of Kimi K3's 2.8 trillion.** The book's implicit premise, that frontier-grade performance requires frontier-grade mass, now requires qualification. Yet the weights remain unreleased and no license text exists, so whether the physical wall has lowered is something no one can yet measure. And where Kimi K3 released first and bound afterward by license text, GLM-5.3 partitions the release itself by time, before issuing any text — **the second form of Privileged Open.** The verification is recorded in Addendum 2 to Chapters 3 and 4.

**Addendum (October 18, 2026): The second form returned to the first form in two weeks.** 
On August 27–28, 2026, Z.ai published the GLM-5.3 weights (753B, 756 GB) on Hugging Face and disclosed the license text, the "GLM-5.3 License," at the same time. It is not MIT. Model-as-a-Service operators whose aggregate revenue exceeds US$10 billion must pass Z.AI's security review before commercial use — **the wall of time dissolved, and the review moved into the text.** Under independent measurement (Artificial Analysis Intelligence Index v4.3.2), GLM-5.3 scores 45 and Kimi K3 scores 44: a model one-quarter the size drew level, one point apart. Meanwhile, DeepSeek published V4.1 Flash (September 10, 552B) and V4.1-Flash-1017 (October 17) under the MIT License, with no threshold clause. **"Chinese open weights" cannot be described by a single condition.** The verification is recorded in Addendum 3 to Chapters 3 and 4. The reported Hong Kong IPO filing by Moonshot (Reuters, September 3) is recorded as [Reporting] in Addendum 2 to Chapter 8.

**Addendum (October 19, 2026): U.S. open weights have rejoined the line. Their license drew the same line as Kimi K3.** 
On October 15, 2026, Meta published the weights of Muse Spark Open (816B, 42B active) on Hugging Face. Under independent measurement (Artificial Analysis Intelligence Index v4.3.2), it scores 39—far above gpt-oss-120b (12) and Llama 4 Maverick (9), the two U.S. models this book used as evidence—narrowing the gap to the highest Chinese score (GLM-5.3 at 45) to six points. Its license, the "Muse Model License," drops the MAU clause and instead requires a separate written agreement with Meta for Model-as-a-Service businesses whose aggregate gross revenue, including affiliates, exceeds US$20 million over any consecutive twelve months — **the same amount and the same period as the Kimi K3 License.** The distributed BF16 weights total about 1.64 TB. Meta wrote that the model "runs on your desktop" using two Mac Studios, but the two machines' combined unified memory is one terabyte, and the precision used is not stated. **Privileged Open is not an attribute of a country.** The verification is recorded in Addendum 2 to Chapter 1 and Addendum 4 to Chapters 3 and 4.

**Addendum (December 5, 2026): When the ruler changed, the gap quadrupled. The weight of the top door did not change.**
On October 27, 2026, Artificial Analysis revised its Intelligence Index to v5. Private evaluations now make up about 60% of the index, and according to the company's announcement, the gap between the top closed and top open-weight models **widened from 3 points to 12.** GLM-5.3 fell from 45 to 32 and Muse Spark Open from 39 to 25, while **Kimi K3, the starting point of this book, has no number on the current version.** As of December 5 (v5.0.2), the leader, Claude Fable 5.2, scores 65 and the top open-weight model, Kimi K3.1 Pro (weights released November 4), scores 47—a gap of 18 points. Kimi K3.1 Pro's distribution size is the same 1.56 TB as Kimi K3, and **its license is word for word identical except for the name.** On December 1, Amazon released Amazon Ergo (1.1T, 626 GB), which at 38 became the top U.S. open-weight model. Its license also requires a separate agreement for Model-as-a-Service businesses with total revenue above US$20 million over twelve consecutive months — **the third license to draw the same line.** Meanwhile, GLM-5.4 and MiniMax M4 were launched without their weights, pending safety work: **the time barrier has returned.** On distillation, accusations from three U.S. agencies and Anthropic were added, but there is still no third-party verification. The U.S. review framework was reported to have been completed as a seven-page document but was withheld in full, and state controls have begun to target compute and procurement. The verification is recorded in the addenda to Chapters 1, 2, 3, 4, 6, 7, and 8.

**Addendum (December 27, 2026): One step down, the door became lighter. More hands appeared in front of it.**
In December, DeepSeek V4.1 Flash 1214 (MIT), Mistral 5 Flash, and GLM-5.4 released their weights. Mistral 5 Flash's distribution size is about 258 GB, roughly one-sixth of the leader Kimi K3.1 Pro (1.56 TB), and its developer lists **eight H100s** as sufficient hardware. Under independent measurement (Artificial Analysis Intelligence Index v5.1.1), Kimi K3.1 Pro scores 43, DeepSeek 40, and GLM-5.4 and Mistral 5 Flash 37 each. The top closed model scores 65, a gap of 22 points. The licenses moved as well. The security-review threshold in the GLM-5.4 License **was rewritten from US$10 billion to US$1 billion about four hours after the first commit.** The Mistral 5 license requires an agreement from any business that provides the model to others, regardless of revenue. In the U.S. Congress, a bill that would publicly list the companies and models involved in distillation (S. 6088) passed both chambers, and **a bill requiring identity registration to download weights (the TRACE Act)** was introduced. The verification is recorded in the addenda to Chapters 1 through 8.

---

## 📄 Document

| File | Language | Content |
| --- | --- | --- |
| [frontier-grade-open-weights_JP.md](./docs/jp/frontier-grade-open-weights_JP.md) | 🇯🇵 Japanese | Full text (Japanese edition) |
| [frontier-grade-open-weights_EN.md](./docs/en/frontier-grade-open-weights_EN.md) | 🇺🇸 English | Full text (English edition) |

---

## 🔄 Update History

This is a **continuously observed** open-source book. Because its subject is still in motion, each new fact is added as an addendum, and **each version records whether the earlier text held or failed.**

| Version | Date | Contents |
| --- | --- | --- |
| [**v1.9**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.9) | 2026-12-28 | Rewrote the wording and formatting of every chapter so the book reads as a book rather than a paper (Japanese and English). Conclusions, figures, diagrams, tables, references, and addendum dates are unchanged |
| [**v1.8**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.8) | 2026-12-27 | Added Intelligence Index v5.1, the lag of laptop-sized models (Epoch AI), the weight releases of DeepSeek V4.1 Flash 1214, Mistral 5 Flash, and GLM-5.4, the rewritten threshold in the GLM-5.4 License, the Mistral 5 license, the unreleased weights of Kimi K3.2 Flash and MiniMax M4, the Export Controls Modernization Act (S. 6088), the four-state lawsuit, and the TRACE Act (Prologue, Chapters 1 through 8, and Epilogue) |
| [**v1.7**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.7) | 2026-12-05 | Added Intelligence Index v5, Kimi K3.1 Pro, Amazon Ergo, the unreleased weights of GLM-5.4 and MiniMax M4, the distillation accusations by Anthropic and the U.S. government, the withholding of the U.S. review framework, and the BIS rule, House report, and Moonshot IPO reporting (Prologue, Chapters 1, 2, 3, 4, 6, 7, 8, and Epilogue); corrected Kimi K3's active parameters in llms.txt to 104B (about 3.7%) |
| [**v1.6**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.6) | 2026-10-19 | Added Meta's Muse Spark Open (weight release, independent measurement, and the Muse Model License) (Chapters 1, 3, and 4) |
| [**v1.5**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.5) | 2026-10-18 | Added GLM-5.3 weight release and license text, DeepSeek V4.1 Flash, and the reported Moonshot IPO filing (Prologue, Chapters 3, 4, and 8) |
| [**v1.4**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.4) | 2026-09-25 | Added the gap as described before Congress, the revised evaluation index, the distillation estimate, Hugging Face primary documents, and adoption metrics (Prologue, Chapters 1, 2, 6, 7, and 8). Corrected the ATOM Report reversal date in Chapter 8 |
| [**v1.3**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.3) | 2026-08-20 | Removed solicitation section |
| [**v1.2**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.2) | 2026-08-17 | Added GLM-5.3 (Chapters 3 and 4) |
| [**v1.1**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.1) | 2026-07-28 | Added the weight release and license confirmation (Chapters 3 and 4) |
| [**v1.0**](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases/tag/v1.0) | 2026-07-23 | Initial release |

See [Releases](https://github.com/Leading-AI-IO/frontier-grade-open-weights/releases) for details on each version.

---

## 📑 Table of Contents

- **Prologue:** The Day Everyone Said It Was Open
- **Chapter 1:** Six Months Had Become Three
- **Chapter 2:** Who Measured That Number?
- **Chapter 3:** The Open Door That Weighs 1.7 Terabytes
- **Chapter 4:** Release Without a License
- **Chapter 5:** The Day Intelligence Stopped Being the Product
- **Chapter 6:** Distillation: An Allegation Not Yet Proven
- **Chapter 7:** There Is an Outside to the Review System
- **Chapter 8:** The Day Openness Became the Language of the State
- **Final Chapter:** Beyond Privileged Open

---

## 🔗 Related Projects

This book is part of an interconnected ecosystem of open-source projects.

| Project | Description | Link |
| --- | --- | --- |
| **The AI Strategist**               | Defining the AI Strategist role with practical frameworks for the BTC intersection                              | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)              |
| **Depth & Velocity**                | A methodology for new business development in the generative AI era                                             | [GitHub](https://github.com/Leading-AI-IO/depth-and-velocity)             |
| **The Silence of Intelligence**     | Systematizing Anthropic CEO Dario Amodei's philosophy — Industry Anatomy Series #2                              | [GitHub](https://github.com/Leading-AI-IO/the-silence-of-intelligence)    |
| **The Anatomy of Anthropic**        | A comprehensive dissection of Anthropic's strategy, products, research, and safety                              | [GitHub](https://github.com/Leading-AI-IO/the-anatomy-of-anthropic)       |
| **The Palantir Impact**             | Dissecting Palantir Foundry's ontology strategy — Industry Anatomy Series #1                                    | [GitHub](https://github.com/Leading-AI-IO/palantir-ontology-strategy)     |
| **What They Won't Teach You**       | What the AI-advantaged generation won't teach you about AI and the "Thinking OS"                                | [GitHub](https://github.com/Leading-AI-IO/what-they-wont-teach-you)       |
| **The Edge of Intelligence**        | When AI runs on your device: the end of cloud, the beginning of edge                                            | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)           |
| **The Redesign of Design Strategy** | Redefining design strategy, including a structural analysis of IDEO's decline                                   | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)  |
| **The Orchestrator**                | The first-ever definition of the rarest role in the AI era                                                      | [GitHub](https://github.com/Leading-AI-IO/the-orchestrator-in-the-ai-era) |
| **Advertising, Redesigned**         | An open-source book exploring the future of advertising in the AI era through strategic analysis of 7 companies | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)         |
| **The AI Organization**             | The root cause of AI failure is not technology. Organizational theory for the AI era                            | [GitHub](https://github.com/Leading-AI-IO/the-ai-organization)  |
| **The Structural Shift from SaaS**  | SaaS Is Dead: The Structural Shift from SaaS to Service-as-a-Software                                           | [GitHub](https://github.com/Leading-AI-IO/saas-is-dead-the-next-ai-business-model)  |
| **The 10:80:10 Principle**          | The optimal balance for human-AI synergy:「10:80:10」in the AI era.                                             | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)  |
| **A Trillion Dollars and a Firebomb** | The Parallel Realities of the AI Era | [GitHub](https://github.com/Leading-AI-IO/a-trillion-and-a-firebomb) |
| **The End of the Attention Economy** | The End of the Attention Economy. What Should the Next SNS Look Like? | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)  |
| **The Growth Engine of Anthropic** | Decoding the $1T Trajectory | [GitHub](https://github.com/Leading-AI-IO/the-growth-engine-of-anthropic)  |
| **The Agentic Commerce Economy** | When AI Agents Buy, the Advertising Model Paradigm Shift | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)  |
| **Will ai break the planet** | The AI Infrastructure Boom and the Race Against the Climate's Point of No Return | [GitHub](https://github.com/Leading-AI-IO/will-ai-break-the-planet)  |
| **The-forward-deployed-shift** | The Forward Deployed Shift — Where Value Survives When "Building" Is Over | [GitHub](https://github.com/Leading-AI-IO/the-forward-deployed-shift)  |
| **Earned-ai-model-optionality** | AI Models Are Switchable. But Only for Companies That Made Them So | [GitHub](https://github.com/Leading-AI-IO/earned-ai-model-optionality)  |
| **Us-china-ai-competition** | The Layers of US-China AI Competition — What is being decided is not who is stronger, but who writes the terms | [GitHub](https://github.com/Leading-AI-IO/us-china-ai-competition)  |
| **The China AI Registry** | The five Chinese AI models you can name are under 1% of the ones China counts | [GitHub](https://github.com/Leading-AI-IO/the-china-ai-registry)  |
| **The AI Forecast Registry** | The AI Forecast Registry — Recording What Was Predicted, Before It Resolves | [GitHub](https://github.com/Leading-AI-IO/the-ai-forecast-registry)  |
| **the Japan Breach Registry 2026** | The Japan Breach Registry 2026 | [GitHub](https://github.com/Leading-AI-IO/the-japan-breach-registry-2026)  |
| **Enterprise Security in The AI Era** | Where the Patch Ends — Reading Enterprise Security in the AI Era from the World’s Proposals | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era)  |
| **User Interface in the AI Era** | User Interface in the AI Era: Redefining the Relationship Between Humans and AI | [GitHub](https://github.com/Leading-AI-IO/user-interface-in-the-ai-era)  |
| **Which Jobs Disappear First in the AI Era** | Which Jobs Disappear First in the AI Era — What the Evidence Says About AI and Employment | [GitHub](https://github.com/Leading-AI-IO/which-jobs-disappear-first-in-the-ai-era)  |

---

## 👤 Author

**Satoshi Yamauchi** (山内 怜史)<br>

* **AI Strategist & Business Designer at Sun Asterisk Inc.**

* **Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/)**

* Over 15 years of experience spanning Business, Technology, and Creative domains. Led 40+ projects as PL/PM at Future Architect (IT consulting), then drove business strategy and new business development at Recruit. Currently at Sun Asterisk as a Business Designer and AI Strategist, where he developed “Depth & Velocity”—a methodology for new business development powered by generative AI.

* This project is part of the research by Leading.AI.

* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)

* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 🤝 Contributing

Issues and Pull Requests are welcome. Contributions are appreciated, including feedback on the book's structural analysis; new primary sources and current information on open-weight models, AI evaluation, inference infrastructure, licensing, AI regulation, and geopolitics; corrections; and translations.

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
