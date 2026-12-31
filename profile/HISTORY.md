# Open releases since 2023

**English** · [한국어](HISTORY.ko.md) · [QuantumAI Inc.](https://github.com/quantumaikr)

QuantumAI Inc. has published open language models since May 2023. This page records what was released, how it was received and what it was for.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-en-dark.svg">
    <img src="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-en-light.svg" alt="Timeline from KoreanLM in May 2023 through Llama 2 70B, Falcon 180B, Gemma 7B, QDing and quant.cpp to QuantumAI in December 2026." width="100%">
  </picture>
</p>

## In numbers

| | As of 31 December 2026 |
|---|---|
| Model repositories on [Hugging Face](https://huggingface.co/quantumaikr) | **57** (43 from 2023, 3 from 2024, 11 from 2026) |
| Downloads since release | **866,828** |
| Largest model fine-tuned and released | **180 billion parameters** (three Falcon 180B models) |
| Best leaderboard position we can document | **10th of 772 models**, Open LLM Leaderboard, 17 August 2023 |
| Models with more than 10,000 downloads | 19 |

Downloads are Hugging Face's own all-time counts. They include automated requests such as benchmark runs, so they are not a count of users. The 57 repositories include LoRA adapters, converted and quantised versions as well as separately trained models.

## Timeline

| When | Release | Notes |
|---|---|---|
| May 2023 | [KoreanLM](https://huggingface.co/quantumaikr/KoreanLM) | Our first Korean language model project, with code on [GitHub](https://github.com/quantumaikr/KoreanLM) |
| July 2023 | [QuantumLM](https://huggingface.co/quantumaikr/QuantumLM-70B-hf) 7B, 13B and 70B | Llama 2 fine-tuned for conversation, starting in the week Llama 2 was released |
| August 2023 | [Llama 2 70B Korean](https://huggingface.co/quantumaikr/llama-2-70b-fb16-korean) | Our most downloaded model, with 62,276 downloads |
| August 2023 | [KoreanLM 1.5B](https://huggingface.co/quantumaikr/KoreanLM-1.5b) and [3B](https://huggingface.co/quantumaikr/KoreanLM-3B) | Smaller Korean models |
| September 2023 | [Falcon 180B](https://huggingface.co/quantumaikr/falcon-180B-chat-instruct), [three fine-tuned versions](https://huggingface.co/quantumaikr/falcon-180B-WizardLM_Orca) | Released in the days after Falcon 180B itself. Full precision needs about eight 80 GB GPUs |
| September 2023 | [Plankton](https://huggingface.co/quantumaikr/plankton-500M) 100M and 500M | Experiments with very small models |
| December 2023 | [Quantum v0.01](https://huggingface.co/quantumaikr/quantum-v0.01) and [DPO version](https://huggingface.co/quantumaikr/quantum-dpo-v0.1) | 7B models, the second trained on preferences |
| February 2024 | [Gemma 7B](https://huggingface.co/quantumaikr/gemma-7b-it-ko) and [2B](https://huggingface.co/quantumaikr/gemma-2b-it-ko) Korean | Korean versions within days of the Gemma release |
| July 2025 | QDing | An AI code editor based on the open-source Void editor, kept as an archive |
| March 2026 | [quantumrag](https://github.com/quantumaikr/quantumrag), [quant.cpp](https://github.com/quantumaikr/quant.cpp) | Document retrieval, and a language model engine in pure C |
| November 2026 | [findr](https://github.com/quantumaikr/findr) and its [models](https://huggingface.co/quantumaikr/findr-models) | Local file search with small models that run on the user's PC |
| November 2026 | [max 0.1B](https://huggingface.co/quantumaikr/max-0.1b-v1) | A Korean-first base model of 109.5 million parameters, trained on 10 billion tokens |
| December 2026 | [QuantumAI](https://github.com/quantumaikr/quantumai-overview) | A desktop app that does office work locally and checks the result |

## The leaderboard record

In August 2023, Hugging Face's Open LLM Leaderboard was a widely used public comparison of open models. An [archived copy of 17 August 2023](https://github.com/dsdanielpark/open-llm-leaderboard-report/blob/main/assets/20230817/20230817.csv), kept by an independent developer, lists 813 entries for 772 different models:

| Model | Position | Average score |
|---|---:|---:|
| [llama-2-70b-fb16-guanaco-1k](https://huggingface.co/quantumaikr/llama-2-70b-fb16-guanaco-1k) | **10th** | 71.41 |
| [llama-2-70b-fb16-korean](https://huggingface.co/quantumaikr/llama-2-70b-fb16-korean) | 25th | 69.93 |

The first place that day scored 73.13. Positions changed quickly: the same models were 21st and 41st a week later. The leaderboard has since been retired, and some of its tests were found to have leaked into training data across the field. We cite it as a record of its time, not as a measure of quality today.

## What changed, and why

In 2023 we worked on ever larger models, up to 180 billion parameters, which need data-centre GPUs to run. Since 2026 we have worked in the other direction: small and mid-sized models that run on a PC, with an engine that calculates and an app that checks the result. The question is no longer how large a model we can release, but how much real work it can finish on hardware a company already owns.

## Using these models

Most models from 2023 are for research. Many carry a CC BY-NC 4.0 license or the terms of the model they are based on, and they are no longer updated. Please check each model page before use.
