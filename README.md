<img src="assets/architecture/header-5g-ran-intelligence.png" width="100%" alt="5G RAN Intelligence, the platform of the AI-Powered 5G RAN Diagnosis Assistant">

# AI-Powered 5G RAN Diagnosis Assistant

A research prototype for 5G RAN KPI forecasting, anomaly detection, probable fault scenario analysis, explainable AI and 3GPP document retrieval.

**[Open the live demonstration](https://5g-ran-intelligence.streamlit.app)** (free, English and French, recorded data)

> This repository presents the project. It contains no source code.

## The engineering problem

A radio access network produces many indicators, several times per second. When the service degrades, an engineer must answer three questions quickly: is this abnormal, what does it look like, and which part of the specifications helps to check it?

A model that only returns a score does not answer them. A language model that answers freely can invent facts. This project studies a middle way: **code establishes the facts, models give probable readings, and every output shows its evidence and its limits.**

## What the platform does

- **Shows** the indicators of recorded 5G sessions over time.
- **Forecasts** the load, the throughput, the signal level and the block errors.
- **Raises an alarm** when the measurements leave the forecast.
- **Names a probable scenario**, or abstains when no reading is reliable.
- **Explains the model** with SHAP, which describes the model and not the cause.
- **Cites 3GPP clauses** as background, or none when no clause is close enough.
- **Writes a diagnosis report** with deterministic code, for an engineer to verify.

It does not control a network, change a configuration or prove a root cause.

## High-level architecture

<img src="assets/architecture/high-level-architecture.png" width="100%" alt="Eight steps: recorded 5G measurements, KPI forecasting, anomaly detection, probable scenario and 3GPP retrieval side by side, deterministic diagnosis report, optional AI Explanation, and the engineer who decides">

## Gallery

All views come from the public demonstration. They show recorded laboratory data and development alarms only.

<img src="assets/screenshots/01-overview.png" width="100%" alt="Overview page of the platform">

*Overview. The panorama was made with an AI tool. It does not show the test network.*

<img src="assets/screenshots/02-kpi-forecasting.png" width="100%" alt="Measured and predicted downlink load over two minutes">

*KPI forecasting: measured and predicted downlink load, 100 ms ahead.*

<img src="assets/screenshots/03-anomaly-detection-results.png" width="100%" alt="Detector evaluation: PR-AUC 0.723 on synthetic anomalies, ROC-AUC 0.500 on real jamming">

*Anomaly detection: the positive and the negative result are shown side by side.*

<img src="assets/screenshots/04-explainability-shap.png" width="75%" alt="Five beams showing how much each KPI pushed the model">

*Explainability: how much each indicator pushed the model. This is not evidence of a cause.*

<img src="assets/screenshots/05-diagnosis-evidence-board.png" width="100%" alt="Diagnosis page with a probable synthetic category and the computed facts">

*Diagnosis: a probable resemblance to a synthetic scenario, with the facts behind it.*

<img src="assets/screenshots/06-3gpp-references.png" width="100%" alt="List of 3GPP clauses cited as background">

*3GPP references: clause, version and page, cited as background only.*

<img src="assets/screenshots/07-ai-explanation.png" width="100%" alt="Sentences labelled AI, checked or Engine">

*AI Explanation, experimental: each sentence says whether the language model or the engine wrote it.*

<img src="assets/screenshots/08-french-interface.png" width="100%" alt="Forecasting page in French">

*The same platform in French.*

## Selected results

| Subject | Result | Reference | Status |
|---|---|---|---|
| Load and throughput forecast | Error 32 to 37% lower | Persistence (repeat the last value) | Test, real data |
| Block error forecast | 9% worse at 100 ms, 24% better at 1 s, 8% better at 5 s | Persistence | Test, real data, mixed |
| Signal level (RSRP) forecast | **No gain** | Persistence | Test, real data, negative |
| Synthetic anomalies, per time step | PR-AUC 0.723 (95% interval 0.588 to 0.862) | Chance: 0.524 | Test, synthetic data |
| Synthetic anomalies, per event | 8 of 15 events found before the alarm rule, 7 after it: **not significantly better than random alarms** | Random alarms: 59% and 38% on average | Test, synthetic data, negative |
| Real jamming | PR-AUC 0.194, **chance level** | Chance: 0.193 | Test, real data, negative |
| Probable scenario | Macro-F1 0.68 on events | Random draw: 0.04 | Cross-validation, synthetic data |
| 3GPP retrieval | Relevant clause in the first five for 19 of 23 questions with the relevance filter of the platform, 21 without it | Word search: 19 of 23 | Questions written and judged by the AI assistant |
| AI Explanation | 0 wrong among 555 accepted sentences | None allowed | 20 development alarms, read by the AI assistant, not independent |

## Technology stack

Python, Streamlit, Plotly, LightGBM, PyTorch, TreeSHAP, Sentence Transformers, BM25, Ollama, Qwen2.5.

Data: [TelecomTS](https://huggingface.co/datasets/AliMaatouk/TelecomTS), recorded on a laboratory 5G network, and the [Irish 5G dataset](https://github.com/uccmisl/5Gdataset) for a transfer test.

## Limitations

- Real jamming is not detected better than chance.
- The ten fault scenarios are synthetic. A scenario is a probable resemblance, never a proven cause.
- SHAP explains the model, not the cause.
- The gains of the forecasts mostly disappear on an unseen application or network.
- AI Explanation is experimental and limited to 20 development alarms. When a sentence fails its check, the text of the deterministic engine is used.
- The independent validation, planned on 30 reserved alarms and 10 constructed cases, was not performed.
- No telecommunications expert reviewed the judgments.
- The system was not tested on an operator network.

## Author and contact

**El Mahdi KECHBAL**, through the GitHub profile [EL-MAHDI-K](https://github.com/EL-MAHDI-K).

Designed and directed by El Mahdi KECHBAL. An AI assistant wrote the code and drafted the documents under his direction.

## Rights and access to the source code

> **Source code.** The implementation is maintained in a private repository. It may be shown on request for academic or professional review, subject to my written authorization. A request does not grant access, and access does not grant any right to reuse the work.

Copyright © 2026–2027 El Mahdi KECHBAL. All rights reserved.

The terms are in [LICENSE](LICENSE). Elements that belong to others, or on which no exclusive right is claimed, are listed in [NOTICE.md](NOTICE.md).
