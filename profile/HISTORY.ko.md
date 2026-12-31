# 2023년부터의 공개 이력

[English](HISTORY.md) · **한국어** · [(주)퀀텀아이](https://github.com/quantumaikr/.github/blob/main/profile/README.ko.md)

(주)퀀텀아이는 2023년 5월부터 언어 모델을 공개해 왔습니다. 무엇을 공개했고, 어떤 반응을 얻었고, 왜 만들었는지 남기는 기록입니다.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-ko-dark.svg">
    <img src="https://raw.githubusercontent.com/quantumaikr/.github/main/profile/assets/timeline-ko-light.svg" alt="2023년 5월 KoreanLM부터 Llama 2 70B, Falcon 180B, Gemma 7B, QDing, quant.cpp를 거쳐 2026년 12월 QuantumAI까지의 연표." width="100%">
  </picture>
</p>

## 숫자로 보기

| | 2026년 12월 31일 기준 |
|---|---|
| [Hugging Face](https://huggingface.co/quantumaikr) 모델 저장소 | **57개** (2023년 43개, 2024년 3개, 2026년 11개) |
| 공개 이후 다운로드 | **866,828회** |
| 미세조정해 공개한 가장 큰 모델 | **1,800억 파라미터** (Falcon 180B 기반 3종) |
| 기록으로 확인되는 최고 순위 | **772개 모델 중 10위**, Open LLM Leaderboard, 2023년 8월 17일 |
| 다운로드 1만 회를 넘은 모델 | 19개 |

다운로드는 Hugging Face가 집계한 누적 수치입니다. 벤치마크 실행 같은 자동 요청이 포함되므로 사용자 수가 아닙니다. 저장소 57개에는 따로 학습한 모델과 함께 LoRA 어댑터, 변환판, 양자화판이 들어 있습니다.

## 연혁

| 시기 | 공개한 것 | 설명 |
|---|---|---|
| 2023년 5월 | [KoreanLM](https://huggingface.co/quantumaikr/KoreanLM) | 첫 한국어 언어 모델 프로젝트. 코드는 [GitHub](https://github.com/quantumaikr/KoreanLM)에 있습니다 |
| 2023년 7월 | [QuantumLM](https://huggingface.co/quantumaikr/QuantumLM-70B-hf) 7B, 13B, 70B | Llama 2가 나온 주부터 시작한 대화용 미세조정 |
| 2023년 8월 | [Llama 2 70B 한국어](https://huggingface.co/quantumaikr/llama-2-70b-fb16-korean) | 가장 많이 내려받은 모델, 62,276회 |
| 2023년 8월 | [KoreanLM 1.5B](https://huggingface.co/quantumaikr/KoreanLM-1.5b), [3B](https://huggingface.co/quantumaikr/KoreanLM-3B) | 더 작은 한국어 모델 |
| 2023년 9월 | [Falcon 180B](https://huggingface.co/quantumaikr/falcon-180B-chat-instruct) 기반 [미세조정 3종](https://huggingface.co/quantumaikr/falcon-180B-WizardLM_Orca) | Falcon 180B가 나온 직후 공개. 온전히 실행하려면 80 GB GPU가 약 8장 필요합니다 |
| 2023년 9월 | [Plankton](https://huggingface.co/quantumaikr/plankton-500M) 100M, 500M | 아주 작은 모델 실험 |
| 2023년 12월 | [Quantum v0.01](https://huggingface.co/quantumaikr/quantum-v0.01), [DPO판](https://huggingface.co/quantumaikr/quantum-dpo-v0.1) | 7B 모델. DPO판은 선호도 학습을 적용했습니다 |
| 2024년 2월 | [Gemma 7B](https://huggingface.co/quantumaikr/gemma-7b-it-ko), [2B](https://huggingface.co/quantumaikr/gemma-2b-it-ko) 한국어판 | Gemma 공개 며칠 안에 만든 한국어판 |
| 2025년 7월 | QDing | 오픈소스 편집기 Void를 바탕으로 만든 AI 코드 편집기. 기록으로 보관합니다 |
| 2026년 3월 | [quantumrag](https://github.com/quantumaikr/quantumrag), [quant.cpp](https://github.com/quantumaikr/quant.cpp) | 문서 검색 엔진과 순수 C 언어 모델 엔진 |
| 2026년 11월 | [findr](https://github.com/quantumaikr/findr/blob/main/README.ko.md)와 [전용 모델](https://huggingface.co/quantumaikr/findr-models) | 사용자 PC에서 도는 작은 모델을 쓴 로컬 파일 검색 |
| 2026년 11월 | [max 0.1B](https://huggingface.co/quantumaikr/max-0.1b-v1) | 한국어 중심 기초 모델. 1억 950만 파라미터, 100억 토큰 학습 |
| 2026년 12월 | [QuantumAI](https://github.com/quantumaikr/quantumai-overview/blob/main/README.ko.md) | 사무 업무를 PC에서 처리하고 결과를 확인하는 데스크톱 앱 |

## 리더보드 기록

2023년 8월, Hugging Face의 Open LLM Leaderboard는 공개 모델을 비교하는 대표적인 순위표였습니다. 한 개발자가 독립적으로 보관한 [2023년 8월 17일 자료](https://github.com/dsdanielpark/open-llm-leaderboard-report/blob/main/assets/20230817/20230817.csv)에는 서로 다른 모델 772개, 813개 항목이 있습니다.

| 모델 | 순위 | 평균 점수 |
|---|---:|---:|
| [llama-2-70b-fb16-guanaco-1k](https://huggingface.co/quantumaikr/llama-2-70b-fb16-guanaco-1k) | **10위** | 71.41 |
| [llama-2-70b-fb16-korean](https://huggingface.co/quantumaikr/llama-2-70b-fb16-korean) | 25위 | 69.93 |

그날 1위의 점수는 73.13이었습니다. 순위는 빠르게 바뀌어, 일주일 뒤 두 모델은 21위와 41위였습니다. 이 순위표는 이후 운영을 마쳤고, 일부 시험 문항이 업계 전반의 학습 데이터에 섞였다는 문제도 드러났습니다. 지금의 품질을 말하는 수치가 아니라 당시의 기록으로 소개합니다.

## 무엇이 왜 달라졌나

2023년에는 데이터센터용 GPU가 있어야 실행할 수 있는 1,800억 파라미터 모델까지, 점점 더 큰 모델을 다뤘습니다. 2026년부터는 반대 방향으로 갑니다. PC에서 도는 중소형 모델에, 계산하는 엔진과 결과를 확인하는 앱을 더합니다. 얼마나 큰 모델을 공개할 수 있는지가 아니라, 회사에 이미 있는 장비로 실제 업무를 얼마나 끝낼 수 있는지를 묻습니다.

## 모델을 사용할 때

2023년에 공개한 모델은 대부분 연구용입니다. CC BY-NC 4.0이나 바탕이 된 모델의 조건을 따르는 경우가 많고, 더 이상 갱신하지 않습니다. 사용하기 전에 각 모델 페이지를 확인해 주세요.
