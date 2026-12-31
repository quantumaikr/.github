<p align="center">
  <img src="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/hero.en.png" alt="QuantumAI: local AI that does the work, then proves it. Ask, build, verify, report, undo." width="100%">
</p>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/quantumaikr/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="#products">Products</a> · <a href="#open-source">Open source</a> · <a href="https://quantumai.kr/">quantumai.kr</a>
</p>

<p align="center">
  <a href="https://github.com/quantumaikr/quant.cpp"><img alt="GitHub stars of quant.cpp" src="https://img.shields.io/github/stars/quantumaikr/quant.cpp?style=flat&label=quant.cpp&color=2f5bd8"></a>
  <a href="https://github.com/quantumaikr/KoreanLM"><img alt="GitHub stars of KoreanLM" src="https://img.shields.io/github/stars/quantumaikr/KoreanLM?style=flat&label=KoreanLM&color=2f5bd8"></a>
  <a href="https://huggingface.co/quantumaikr"><img alt="57 models on Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-57%20models-ffb000"></a>
</p>

**QuantumAI Inc. ((주)퀀텀아이) builds AI that works on your own PC and shows the evidence for its results.**

Office files, building models and inspection drawings often cannot leave the company. We bring the model to the data, and we keep apart the jobs that AI does well and the jobs it should not do alone.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/principle-en-dark.svg">
    <img src="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/principle-en-light.svg" alt="AI interprets the request, an engine calculates, the app checks the result, and a person decides." width="100%">
  </picture>
</p>

## Products

| Product | What it does | Status |
|---|---|---|
| [**QuantumAI**](https://github.com/quantumaikr/quantumai-overview) | A desktop app that turns a request into files on your PC, checks them and lets you undo | Pre-release |
| [**findr**](https://github.com/quantumaikr/findr) | Finds files and photos from what you remember about them | Open source, [download](https://github.com/quantumaikr/findr/releases/latest) |
| [**QuantumAI BIM**](https://github.com/quantumaikr/quantumai-bim-overview) | Answers questions about building models and points to the elements behind each number | Working prototype |
| [**QuantumAI Civil**](https://github.com/quantumaikr/quantumai-civil-overview) | Turns handwritten site notes into inspection drawings and quantity tables | In development |
| **IssueWatch** | Turns public news and social posts into a daily report whose numbers can be traced | In development |
| [**JIDO**](https://github.com/quantumaikr/jido-overview) | Finds the official website of a Korean organisation, with evidence | Research, paused |

## What we have measured

| Product | Result | Conditions |
|---|---|---|
| **QuantumAI BIM** | 94.4 out of 100 on real buildings it had not seen | 263 sealed questions, scored once, 27B local model on two GPUs. A 2.3B model scored 74.3 · [details](https://github.com/quantumaikr/quantumai-bim-overview#results) |
| **QuantumAI** | 75 of 84 task runs passed | 42 office, automation, web and code tasks, twice each, one 16 GB GPU · [details](https://github.com/quantumaikr/quantumai-overview#results) |
| **findr** | Right file in the top three for 90% of questions | 288 questions on six synthetic PCs. On 30 new questions about real files it was 53% · [details](https://github.com/quantumaikr/findr#performance) |
| **QuantumAI Civil** | 254 of 254 table rows matched, 2 differences found | Finished drawings of two bridges · [details](https://github.com/quantumaikr/quantumai-civil-overview#results) |

We publish the conditions and the weak results next to the good ones, because a number without them cannot be used to make a decision.

## Open models since 2023

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-en-dark.svg">
    <img src="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-en-light.svg" alt="Timeline from KoreanLM in May 2023 through Llama 2 70B, Falcon 180B, Gemma 7B, QDing and quant.cpp to QuantumAI in December 2026." width="100%">
  </picture>
</p>

- **57 model repositories** on [Hugging Face](https://huggingface.co/quantumaikr), downloaded **866,828 times** since May 2023.
- **10th of 772 models** on the Open LLM Leaderboard of 17 August 2023, with a fine-tuned Llama 2 70B ([archived record](https://github.com/dsdanielpark/open-llm-leaderboard-report/blob/main/assets/20230817/20230817.csv)).
- **Up to 180 billion parameters:** three fine-tuned versions of Falcon 180B in September 2023.

We started with ever larger models. We now use that experience to make smaller ones finish real work on a PC. [Read the full history](https://github.com/quantumaikr/.github/blob/main/profile/HISTORY.md), including what these numbers do and do not show.

## Open source

- [**quant.cpp**](https://github.com/quantumaikr/quant.cpp) runs language models in pure C with no dependencies, and compresses the KV cache so that longer documents fit in memory.
- [**findr**](https://github.com/quantumaikr/findr) is a private, local search for files and photos, built Korean-first for Windows, macOS and Linux.
- [**KoreanLM**](https://github.com/quantumaikr/KoreanLM) is an early Korean language model project from 2023.
- [**quantumrag**](https://github.com/quantumaikr/quantumrag) is a retrieval engine that does the expensive work when documents are indexed.

## Partners

- [**AI Lab**](https://github.com/ailab-kr) is an independent research institute and our research partner. QuantumAI uses its inference engine [Hexa](https://github.com/ailab-kr/hexa) and its evaluation work.
- [**H3Lab**](https://h3lab.kr/) provides AI PCs for running local AI at work.
- **Joint research:** [LECTUS](https://lectus.kr/) on QuantumAI BIM, 서강이엔씨 (Seogang ENC) on QuantumAI Civil, and [BeOK](http://www.beok.co.kr/) on IssueWatch.

## Contact

Product and partnership inquiries: [quantumai.kr](https://quantumai.kr/). For open-source projects, please open an issue in the project's repository.
