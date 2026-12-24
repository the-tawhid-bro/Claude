# The Full Story

*Companion notes for the Short: [How Was ChatGPT Built Without Claude?](https://youtube.com/shorts/MNtdm8kwB0Q)*

> **Disclaimer:** This video and these notes are for **entertainment and educational purposes only**. We are **not insulting, mocking, or defaming anyone**. This is an unofficial project, not affiliated with or endorsed by OpenAI, Anthropic, or any person mentioned. Full disclaimer in the [README](../README.md#disclaimer).

Everyone asks how Sam Altman built ChatGPT without Claude.
Nobody asks who led the team behind GPT-3.

That second question is where the real story lives.

## Chapter 1 — The joke

"How did he build ChatGPT without Claude?" is a joke about how essential Claude feels to builders today. Taken literally, it gets the timeline backwards: ChatGPT launched on **30 November 2022**, and Claude was introduced on **14 March 2023**.

But jokes like this survive because they point at something true. In this case: the two labs are not strangers. They share a starting point.

## Chapter 2 — 2016: Dario joins OpenAI

**Dario Amodei** joined OpenAI in 2016 and rose to **Vice President of Research**. In that role he led the teams that built **GPT-2** and **GPT-3** — the model line ChatGPT would later grow out of.

His sister **Daniela Amodei** was also a senior leader at OpenAI. Both would later co-found Anthropic.

## Chapter 3 — 2017: Learning from human preferences

In June 2017, OpenAI and DeepMind researchers — including Dario Amodei — published work on **learning from human preferences**: instead of hand-writing exactly what an AI should do, show it human judgments of "this behaviour is better than that one" and let it learn from those.

That idea grew into **RLHF** (Reinforcement Learning from Human Feedback), the training approach OpenAI later used to turn a GPT-3.5-series model into ChatGPT, the assistant people could actually talk to.

## Chapter 4 — 2020: GPT-3, then the split

In May 2020, OpenAI published the GPT-3 paper, *Language Models are Few-Shot Learners*. **Tom Brown** was first author; Dario Amodei was among the authors. GPT-3 showed that a large enough language model could perform tasks from just a few examples in the prompt.

Later in 2020, Dario and Daniela Amodei left OpenAI, along with other researchers including Tom Brown.

## Chapter 5 — 2021: Anthropic

In January 2021, the departing researchers founded **Anthropic**, a new AI lab with safety at the centre of its pitch. Dario became CEO; Daniela became President.

So by the time ChatGPT launched, Claude's company already existed — it just had not released its assistant yet.

## Chapter 6 — November 2022 vs March 2023

- **30 November 2022** — OpenAI introduces **ChatGPT**, fine-tuned from a GPT-3.5-series model using RLHF.
- **14 March 2023** — Anthropic introduces **Claude**, after a closed alpha with partners such as Notion, Quora, and DuckDuckGo.

ChatGPT was not built with Claude. But it was built on a foundation — GPT-2, GPT-3, and human-feedback training research — that Claude's future creators helped build at OpenAI.

**Same starting point. Two different roads.**

## Key terms, plainly

| Term | What it means |
| --- | --- |
| **GPT** | OpenAI's family of large language models (Generative Pre-trained Transformer) |
| **GPT-3** | The 175-billion-parameter model from 2020 that showed few-shot learning at scale |
| **GPT-3.5** | The later model series ChatGPT was fine-tuned from |
| **RLHF** | Training a model using human rankings of its answers, so it behaves more like a helpful assistant |
| **Anthropic** | The AI lab founded in 2021 by former OpenAI researchers; maker of Claude |
| **Claude** | Anthropic's AI assistant, introduced 14 March 2023 |

## Accuracy notes

- Sam Altman led OpenAI as CEO; he did not personally code ChatGPT alone. Large models are team efforts.
- Dario Amodei left OpenAI in late 2020, roughly two years before ChatGPT launched. The claim here is about the *foundation* he helped build, not that he shipped ChatGPT.
- Claude existed in closed alpha before its March 2023 introduction. "ChatGPT launched first" is the precise claim.

Every dated claim above is tied to a source in [SOURCES.md](../SOURCES.md).
