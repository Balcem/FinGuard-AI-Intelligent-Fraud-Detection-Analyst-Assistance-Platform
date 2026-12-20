# 🛡️ FinGuard AI

### Intelligent Fraud Detection & Analyst Assistance Platform

\<p align="center">   \<strong>Explainable Machine Learning · Retrieval-Augmented Generation · AI Agents · MLOps\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/LightGBM-ML-00A86B?style=for-the-badge](https://img.shields.io/badge/LightGBM-ML-00A86B?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/GenAI-RAG-7B61FF?style=for-the-badge](https://img.shields.io/badge/GenAI-RAG-7B61FF?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/LangGraph-Agents-1C7C54?style=for-the-badge](https://img.shields.io/badge/LangGraph-Agents-1C7C54?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/MLOps-MLflow%20%7C%20DVC-orange?style=for-the-badge](https://img.shields.io/badge/MLOps-MLflow%20%7C%20DVC-orange?style=for-the-badge)" /> \</p>

\<p align="center">
&#x20; \<em>An intelligent decision-support system that transforms suspicious payment transactions into explainable risk assessments and evidence-grounded investigation reports.\</em>
\</p>

---

## 📌 Overview

**FinGuard AI** is an end-to-end fraud detection and analyst assistance platform designed for **card-not-present (CNP) payment transactions**.

The platform combines machine learning, explainable AI, Retrieval-Augmented Generation (RAG), and tool-using AI agents to support fraud analysts throughout the investigation workflow.

Rather than automatically blocking transactions, FinGuard prioritizes suspicious payments, explains their risk scores, retrieves relevant regulatory guidance, and generates investigation reports backed by traceable evidence.

The system integrates two complementary intelligence pipelines:

- **Transaction Intelligence:** Machine learning-based fraud scoring, probability calibration, risk classification, and feature-level explanations.
- **Investigation Intelligence:** Document retrieval, policy-grounded AI agents, evidence validation, and automated report generation.

Both pipelines are exposed through a FastAPI backend and an interactive analyst dashboard, supported by an end-to-end MLOps lifecycle.

## 🎯 Key Features

| Component                    | Description                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| 🛡️ Fraud Detection          | LightGBM model for ranking suspicious transactions.                                   |
| 📊 Risk Calibration          | Isotonic regression and three risk levels: High, Medium, Low.                         |
| 🔍 Explainable AI            | TreeSHAP-based explanations for individual predictions.                               |
| 📚 Knowledge Base            | 11 policy and regulatory documents indexed into 761 passages.                         |
| 🤖 AI Investigation Agents   | Tool-using agents for transaction analysis and report generation.                     |
| 📑 Evidence-Grounded Reports | Citations for claims and code-verified numerical values.                              |
| ⚡ REST API                   | FastAPI endpoints for scoring, investigations, authentication, and case management.   |
| 🖥️ Analyst Dashboard        | Interactive alert queue, transaction review, and investigation workflow.              |
| 🔄 MLOps                     | Versioning, experiment tracking, model registry, challenger evaluation, and rollback. |
| 📈 Drift Monitoring          | Input distribution and prediction-score monitoring with Evidently and PSI.            |

---

## 🏗️ System Architecture

FinGuard AI follows a modular architecture composed of five main layers.

### High-Level Architecture

```mermaid
flowchart TB
    A["📂 IEEE-CIS Dataset"] --> B["⚙️ Data Engineering"]
    B --> C["🧠 Fraud Detection Engine"]
    D["📚 Policy & Regulatory Documents"] --> E["🔎 RAG Knowledge Base"]

    C --> F["🤖 Investigation Agents"]
    E --> F

    F --> G["⚡ FastAPI Backend"]
    G --> H["🖥️ Analyst Dashboard"]

    I["🔄 MLOps & Governance"] -.-> B
    I -.-> C
    I -.-> E
    I -.-> F

    classDef data fill:#DCEFEA,stroke:#16836B,color:#123F36
    classDef ml fill:#DDEBFA,stroke:#3678B9,color:#173B60
    classDef rag fill:#EEE5FA,stroke:#8561B5,color:#402C64
    classDef app fill:#DFF3E5,stroke:#398A57,color:#194A2B
    classDef ops fill:#FCEBCF,stroke:#C28A32,color:#664716

    class A,B data
    class C ml
    class D,E rag
    class F,G,H app
    class I ops
```

### 1. ⚙️ Data Engineering & Feature Engineering

- IEEE-CIS data ingestion with MD5 integrity verification.
- Schema validation and identity-data integration.
- Missing-value and data-quality analysis.
- Chronological train, validation, and test splitting.
- Construction of 473 model inputs.
- Point-in-time proxy-entity features.
- Leakage prevention and reproducible preprocessing.

### 2. 🧠 Machine Learning & Risk Scoring

The fraud detection engine uses **LightGBM** to identify suspicious transaction patterns in highly imbalanced tabular data.

The prediction pipeline includes:

1. Transaction feature generation.
2. LightGBM fraud scoring.
3. Isotonic regression probability calibration.
4. Risk-band assignment.
5. TreeSHAP feature-contribution analysis.

Three risk categories prioritize analyst reviews:

- 🔴 **High Risk:** Highest-priority transactions.
- 🟠 **Medium Risk:** Transactions requiring further investigation.
- 🟢 **Low Risk:** Lower-priority transactions.

### 3. 📚 RAG Knowledge Base

The knowledge system provides policy and regulatory information to support investigations.

**Knowledge pipeline:**

```text
Policy & Regulatory Documents
             ↓
       Document Parsing
             ↓
    Section-Aware Chunking
             ↓
       761 Passages
             ↓
       BM25 Retrieval
             ↓
      Lexical Re-ranking
             ↓
    Cited Evidence for Agents
```

The knowledge base includes 11 registered documents covering payment fraud, regulatory guidance, risk indicators, and project-specific documentation.

Retrieval uses BM25 with a dense LSA fallback and an abstention mechanism for questions that cannot be sufficiently supported.

### 4. 🤖 AI Investigation Agents

The investigation system uses an orchestrator and specialized tools to collect, interpret, and validate evidence.

Its six main tools are:

| Tool                  | Responsibility                                       |
| --------------------- | ---------------------------------------------------- |
| `fraud_score`         | Retrieve the transaction risk score and probability. |
| `explain_transaction` | Retrieve TreeSHAP-based explanations.                |
| `entity_history`      | Analyze historical proxy-entity activity.            |
| `indicator_map`       | Interpret fraud indicators and reason families.      |
| `policy_search`       | Retrieve relevant policy passages with citations.    |
| `case_store`          | Store and retrieve investigation cases.              |

**Investigation workflow:**

```mermaid
flowchart TD
    A["Analyst Investigation Request"] --> B["Agent Orchestrator"]
    B --> C["Collect Transaction Evidence"]
    C --> D["Retrieve Policy Guidance"]
    D --> E["Interpret Evidence"]
    E --> F["Generate Investigation Report"]
    F --> G{"Evidence Validation"}
    G -->|Pass| H["Verified Case Report"]
    G -->|Fail| I["Safe Fallback Report"]
    H --> J["Analyst Review"]
    I --> J
    J --> K["Analyst Decision"]
```

**Evidence governance principles:**

- Every factual report claim must be supported by a citation.
- Every numerical value must originate from a verified tool output.
- The LLM does not calculate fraud probabilities or model metrics.
- Unsupported claims trigger validation failure and a fallback report.
- The analyst retains the final decision.

### 5. ⚡ Backend & Analyst Dashboard

The FastAPI service exposes the platform through REST endpoints.

Main functionalities include:

- Transaction scoring.
- Alert queue retrieval and filtering.
- Transaction explanations and historical context.
- AI-powered investigations.
- Policy-grounded questions and answers.
- Case management and report retrieval.
- Analyst authentication and decision recording.

The dashboard provides an integrated workflow for reviewing alerts, investigating transactions, consulting evidence, and recording decisions.

---

## 🧰 Technology Stack

| Layer                   | Technologies                                |
| ----------------------- | ------------------------------------------- |
| Programming             | Python                                      |
| Data Engineering        | pandas, NumPy, PyArrow                      |
| Machine Learning        | LightGBM, scikit-learn                      |
| Explainable AI          | TreeSHAP                                    |
| Generative AI           | Ollama, Qwen 2.5 3B                         |
| RAG & Retrieval         | BM25, TF-IDF, LSA, sentence-transformers    |
| Agent Orchestration     | LangGraph                                   |
| Backend                 | FastAPI, Uvicorn                            |
| Frontend                | HTML, CSS, JavaScript                       |
| Data & Model Versioning | DVC                                         |
| Experiment Tracking     | MLflow                                      |
| Data Validation         | Pandera, pytest                             |
| Drift Monitoring        | Evidently, Population Stability Index (PSI) |
| Infrastructure          | Docker, Docker Compose                      |
| CI/CD                   | GitHub Actions                              |

---

## 📊 Model Performance & Evaluation

The model was evaluated on a held-out chronological test month containing **85,430 transactions**, including 2,994 fraudulent transactions.

### Test Results

| Metric             |   LightGBM | Logistic Regression |
| ------------------ | ---------: | ------------------: |
| PR-AUC             | **0.5805** |              0.4194 |
| ROC-AUC            | **0.9068** |              0.8521 |
| Precision @ Top 1% |  **89.2%** |               80.9% |
| Recall @ Top 1%    |  **25.5%** |               23.1% |
| Precision @ Top 5% |  **43.7%** |               32.2% |
| Recall @ Top 5%    |  **62.4%** |               45.9% |

### Additional Results

| Indicator                                  |      Result |
| ------------------------------------------ | ----------: |
| Engineered model inputs                    |         473 |
| Fraud prevalence                           |      3.499% |
| Test PR-AUC 95% interval                   | 0.552–0.609 |
| Calibration ECE before isotonic regression |      0.0178 |
| Calibration ECE after isotonic regression  |  **0.0041** |
| Fraud rate in High Risk band               |       90.1% |
| Correct-section retrieval at rank 1        |       59.7% |
| Registered knowledge passages              |         761 |
| Policy and regulatory documents            |          11 |

**Important:** The model's performance decreases on proxy entities never seen during training. Their test PR-AUC is 0.360. This limitation is explicitly reported and should be considered when interpreting the results.

---

## 🔄 MLOps & Model Governance

FinGuard AI implements a governed model lifecycle designed to support reproducibility, traceability, and controlled model updates.

```mermaid
flowchart LR
    A["📂 Data & Contracts"] --> B["⚙️ Training Pipeline"]
    B --> C["📊 Evaluation"]
    C --> D{"Release Gates"}
    D -->|Approved| E["🏆 Model Registry"]
    D -->|Rejected| F["Further Review"]
    E --> G["🚀 Champion Model"]
    G --> H["📈 Drift Monitoring"]
    H --> I["🔁 Challenger Evaluation"]
    I --> D

    classDef process fill:#DCEFEA,stroke:#16836B,color:#123F36
    classDef decision fill:#FCEBCF,stroke:#C28A32,color:#664716
    classDef registry fill:#DDEBFA,stroke:#3678B9,color:#173B60

    class A,B,C,F,H,I process
    class D decision
    class E,G registry
```

**Implemented capabilities:**

- DVC pipeline and artifact versioning.
- MLflow experiment tracking and model registry.
- Champion/challenger model management.
- Automated release gates and model validation.
- Pandera data contracts.
- Shadow replay and rollback.
- Evidently input-drift monitoring.
- Prediction-score monitoring using PSI.
- GitHub Actions CI and automated tests.

---

## 📂 Repository Structure

```text
FinGuard/
│
├── artifacts/
│   ├── phase2/
│   └── registry.json
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│
├── reports/
│   ├── figures/
│   ├── tables/
│   ├── model_report.md
│   └── ...
│
├── src/
│   └── finguard/
│       ├── data/
│       ├── eda/
│       ├── features/
│       ├── models/
│       ├── evaluation/
│       ├── explain/
│       └── ...
│
├── tests/
├── tools/
│
├── .github/
├── .gitignore
├── dvc.yaml
├── dvc.lock
├── Makefile
├── pyproject.toml
├── requirements.txt
└── README.md
```

*Note: The repository evolves across project phases. Some generated artifacts and local data files may not be included in Git.*

---

## 📂 Dataset

This project uses the public **IEEE-CIS Fraud Detection** dataset, released on Kaggle by Vesta Corporation and the IEEE Computational Intelligence Society.

Dataset characteristics:

- 590,540 labeled transactions.
- 20,663 fraudulent transactions.
- 3.499% fraud prevalence.
- 432 usable columns after integrating transaction and identity data.
- Highly imbalanced and partially anonymized data.

The dataset is not redistributed in this repository.

**Dataset:** [IEEE-CIS Fraud Detection – Kaggle](https://www.kaggle.com/competitions/ieee-fraud-detection)

---

## 🚀 Installation & Execution

### Prerequisites

- Python 3.11+
- Git
- Docker and Docker Compose (for containerized execution)
- Kaggle account and IEEE-CIS dataset files

### 1. Clone the repository

```bash
git clone https://github.com/Balcem/FinGuard-AI-Intelligent-Fraud-Detection-Analyst-Assistance-Platform.git

cd FinGuard-AI-Intelligent-Fraud-Detection-Analyst-Assistance-Platform
```

### 2. Create a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the dataset

Download the IEEE-CIS Fraud Detection dataset from Kaggle and follow the instructions in `data/README.md` for the expected file placement.

### 5. Run the project

Consult the project Makefile, Python package entry points, and deployment configuration for the available pipeline, API, and dashboard commands.

---

## ⚠️ Limitations & Future Improvements

### Current Limitations

- The IEEE-CIS dataset contains anonymized features and does not provide a true customer identifier.
- Proxy-entity grouping is heuristic and must not be interpreted as customer identity.
- Fraud detection performance is weaker on previously unseen entities.
- The later unlabeled dataset supports drift analysis but cannot establish future fraud-detection performance.
- Local small language models can be slow and may require the safe fallback reporting path.

### Future Improvements

- Improve generalization to unseen transaction entities.
- Optimize retrieval accuracy and abstention thresholds.
- Evaluate stronger language models for investigation reports.
- Expand the regulatory knowledge base.
- Improve online inference and monitoring.
- Extend automated model governance and deployment.

---

## 🔐 Responsible AI & Human Oversight

FinGuard AI is an **analyst decision-support platform**, not an autonomous payment-blocking system.

A high-risk prediction indicates that a transaction deserves review; it does not establish that fraud has occurred.

Final decisions remain with authorized human analysts. The system prioritizes explainability, traceable evidence, controlled model releases, and transparent reporting of limitations.

---

## 👩‍💻 Contributors

**Developed by:**

- [Balcem Alaoua](https://github.com/Balcem)
- Emna Gammoudi

**Academic Supervisor:** Sonia Gharsalli

**Institution:** TEK-UP University
**Academic Year:** 2026–2027
**Degree:** Engineering in Data Science & Artificial Intelligence

---

\<p align="center">
&#x20; \<strong>🛡️ FinGuard AI\</strong>
&#x20; \<br/>
&#x20; \<em>You decide. FinGuard gathers the evidence.\</em>
\</p>
