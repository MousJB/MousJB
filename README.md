# 👋 Moustafa Jabie

I build applied AI and optimisation projects: LLM systems and their evaluation, operations research, forecasting and computer vision. Each project states what was measured, on which data, and where it falls short.

🚀 **Start here:** [jp-rag-eval-bench](https://github.com/MousJB/jp-rag-eval-bench) · [agent-eval-harness](https://github.com/MousJB/agent-eval-harness) · [job-shop-scheduler](https://github.com/MousJB/job-shop-scheduler) · [medvision-qa](https://github.com/MousJB/medvision-qa) · [bf-solar-price-battery-demo](https://github.com/MousJB/bf-solar-price-battery-demo)

## 🤖 LLM systems and evaluation

| Project | What it shows | Result | Demo |
|---|---|---|---|
| 📚 [jp-rag-eval-bench](https://github.com/MousJB/jp-rag-eval-bench) | RAG on Japanese PDFs with citations, 2 retrievers × 3 models, judge, CI regression | Hybrid + rerank: right passage ranked first 80% → 96% (56 AI-drafted questions) | [report](https://jp-rag-eval-bench.vercel.app) |
| 🧪 [agent-eval-harness](https://github.com/MousJB/agent-eval-harness) | Japanese support agent with an evaluation harness and CI regression gate | Small model: 80% → 97.5% from prompt v1 to v2 (40 cases) | [report](https://agent-eval-harness-report.vercel.app) |
| 🗾 [jp-telco-intent-finetune](https://github.com/MousJB/jp-telco-intent-finetune) | TF-IDF vs fine-tuned BERT vs few-shot LLMs in Japanese | BERT 96% vs best LLM 98% (GPT-6 Luna) (100 synthetic messages), about 100× faster | [demo](https://jp-telco-intent-demo.vercel.app) |
| 🛡️ [llm-gateway-jp](https://github.com/MousJB/llm-gateway-jp) | Gateway with fallback, PII masking, quotas and audit | 100% success during a simulated primary-model outage (n=50) | [dashboard](https://llm-gateway-jp.vercel.app/dashboard) |
| 🔍 [kensa-ai](https://github.com/MousJB/kensa-ai) | RAG evaluation and error analysis for Japanese documents | Recall@3 88% → 100% vs BM25 (41 synthetic questions) | |
| 💹 [financial-research-rag](https://github.com/MousJB/financial-research-rag) | Five RAG and agent pipelines over financial filings | Runs offline on a synthetic sample with a mock LLM | |
| 🧮 [line-math-tutor](https://github.com/MousJB/line-math-tutor) | Japanese math tutor bot: SymPy grades, the LLM words hints | 60/60 student answers graded correctly | [simulator](https://line-math-tutor.vercel.app/sim) |
| 🛍️ [rakuten-shopping-agent](https://github.com/MousJB/rakuten-shopping-agent) | Japanese shopping assistant, fictional catalog | Budget respected in 100% of responses (15 scenarios) | [demo](https://shopping-agent-demo-mousjb.vercel.app) |
| 🧾 [agent-ia-factures-business-central](https://github.com/MousJB/agent-ia-factures-business-central) | Supplier invoice agent for Dynamics 365 Business Central, human validation | | |

## 📈 Operations research and forecasting

| Project | What it shows | Result |
|---|---|---|
| 🏭 [job-shop-scheduler](https://github.com/MousJB/job-shop-scheduler) | Workshop scheduling with CP-SAT | Total tardiness −78% vs first-come, first-served (instance la01) |
| 📦 [stock-optimizer](https://github.com/MousJB/stock-optimizer) | Demand forecast, then replenishment optimisation | Median cost −51% vs fixed ordering (80 scenarios) |
| 🚚 [lille-routing](https://github.com/MousJB/lille-routing) | Vehicle routing with OR-Tools | Median distance −53% vs order-of-arrival routes (30 days) |
| ☀️ [bf-solar-price-battery-demo](https://github.com/MousJB/bf-solar-price-battery-demo) | Solar forecast → Tokyo price forecast → battery arbitrage, public data | Price MAE −32% vs same hour a week earlier |

## 🩻 Computer vision and medical imaging

Research projects, not medical devices.

| Project | What it shows | Result |
|---|---|---|
| ✅ [medvision-qa](https://github.com/MousJB/medvision-qa) ([demo](https://medvision-qa.vercel.app)) | Verification of classifier versions with patient-level confidence intervals | Data audit: 16.5% of one test set was copied into training |
| 🫁 [cxr-pneumonia-detection](https://github.com/MousJB/cxr-pneumonia-detection) | Detection on chest X-rays, protocol fixed before training | The 384 px model is non-inferior to the 512 px one |
| 🧠 [brain-tumor-mri-classification](https://github.com/MousJB/brain-tumor-mri-classification) | Custom CNN, augmentation, transfer learning | Includes the data-leakage audit of the dataset |
| 🔌 [pcb-defect-detection-yolov8](https://github.com/MousJB/pcb-defect-detection-yolov8) | Defect detection on circuit boards | mAP@0.5 0.888 (139 validation images) |

## 🧩 Also

[job-coach-ai](https://github.com/MousJB/job-coach-ai) and its [frontend](https://github.com/MousJB/job-coach-frontend) ([live](https://job-coach-frontend-theta.vercel.app)) · [ALD/CVD precursor extraction](https://github.com/MousJB/ALD-CVD-Precursors-Extraction-Pipeline) · [vehicle-health-copilot](https://github.com/MousJB/vehicle-health-copilot)

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?style=flat-square&logo=google&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
