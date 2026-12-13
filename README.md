# Federated Web Intrusion Detection under Non-IID and Out-of-Distribution Conditions

## Overview

This repository provides reproducibility resources for the manuscript:

**Federated Web Intrusion Detection under Non-IID and Out-of-Distribution Conditions: An Empirical Evaluation with Explainability Analysis**

**Authors:** Yaqub Hossen, Ishtiaq Ahammad, and Md. Ashikur Rahman Khan

Department of Information and Communication Engineering, Noakhali Science and Technology University, Bangladesh.

## Research Scope

This study systematically evaluates federated learning for multiclass web intrusion detection under heterogeneous client distributions and out-of-distribution (OOD) conditions.

The experimental framework includes:

- Similarity-aware dataset cleaning and partitioning.
- Dataset shift and shortcut learning analysis.
- Character-level TF-IDF and stateless feature hashing.
- Five classical machine learning classifiers.
- Architecture-matched centralized and local-only MLP baselines.
- FedAvg and FedProx under three Non-IID severity levels.
- Optimization sensitivity and scalability analysis.
- OOD generalization and unseen attack detection.
- Multi-seed statistical validation.
- Gradient SHAP-based explainability.

## Repository Resources

| Resource | Description |
|---|---|
| [notebooks/IDS_Experiments.ipynb](notebooks/IDS_Experiments.ipynb) | Original experimental notebook containing implementation code and saved outputs. |
| [notebooks/](notebooks/) | Additional notebook resources, including SHAP recovery materials. |
| [results/FINAL_Complete_Publication.zip](results/FINAL_Complete_Publication.zip) | Original publication archive containing 168 entries, including experimental results, supplementary tables, statistical analyses, and figures. |
| [config/](config/) | Experimental configuration and input fingerprint resources. |
| [data/README.md](data/README.md) | Dataset structure, availability, and access information. |
| [DATA_SOURCES.md](DATA_SOURCES.md) | Candidate data sources, provenance limitations, and redistribution status. |
| [requirements.txt](requirements.txt) | Python software dependencies. |

## Dataset Information

| Dataset | Original samples | Cleaned or filtered samples |
|---|---:|---:|
| Primary dataset | 86,516 | 86,511 |
| OOD dataset | 600 | 516 |

The datasets contain four classes:

| Label | Attack category |
|---|---|
| 0 | Benign |
| 1 | Cross-Site Scripting (XSS) |
| 2 | SQL Injection (SQLi) |
| 3 | Local File Inclusion (LFI) |

The original merged CSV files are not distributed in the current public repository because redistribution permissions for all constituent sources have not been fully established.

Complete record-level source attribution could not be reconstructed from the available compilation records. The OOD dataset is therefore described as a similarity-filtered evaluation dataset rather than a demonstrated source-independent benchmark.

Researchers interested in obtaining the original datasets may contact the corresponding author. Any data sharing is subject to applicable source licences, redistribution permissions, and sensitive-content checks.

See [DATA_SOURCES.md](DATA_SOURCES.md) and [data/README.md](data/README.md) for further details.

## Main Experimental Configuration

| Parameter | Configuration |
|---|---|
| Random seeds | 42, 123, 2026 |
| Primary data split | 70% training, 10% validation, 20% ID testing |
| Main Jaccard similarity threshold | 0.90 |
| Character n-gram range | 3–4 |
| Lexical feature dimension | 5,000 |
| Structural features | 3 |
| Total input dimension | 5,003 |
| MLP hidden layers | 512, 256, 128 |
| Output classes | 4 |
| Federated algorithms | FedAvg, FedProx |
| Non-IID settings | Mild, Medium, Severe |
| Dirichlet concentration parameters | 10.0, 1.0, 0.1 |
| Main federated configuration | 5 clients |
| Scalability evaluation | Up to 120 clients |
| Communication rounds | 20 |
| Main local epochs | 1 |
| Main batch size | 128 |
| Learning rate | 0.01 |
| Momentum | 0.9 |
| Dropout | 0.30 |
| Main FedProx coefficient | 0.01 |

Additional experimental configurations and sensitivity settings are documented in the original notebook.

## Reproduction Instructions

### 1. Clone the repository

```bash
git clone https://github.com/21xYh/Federated-Web-Intrusion-Detection.git
cd Federated-Web-Intrusion-Detection
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain authorised input datasets

The original experimental notebook requires:

- `FINAL_DATASET_SHUFFLED_FIXED.csv`
- `OOD_FINAL_600.csv`

Obtain these files through an authorised access procedure and verify their integrity using the available input fingerprints.

### 4. Configure input and output paths

The original notebook was developed in a Kaggle environment. Its input and output paths may require adjustment when running in another environment.

### 5. Execute the experimental notebook

Open `notebooks/IDS_Experiments.ipynb` and execute the relevant cells sequentially after configuring the required datasets and software environment.

Full experimental reproduction requires authorised dataset access and compatible computational resources. Exact numerical agreement may depend on software versions, hardware, and deterministic execution settings.

## Historical Results and Supplementary Materials

The original publication archive is available at:

[Download FINAL_Complete_Publication.zip](results/FINAL_Complete_Publication.zip)

The archive contains historical experimental results, supplementary tables, statistical analyses, and publication figures.

This archive corresponds to the original experimental outputs. It should not be interpreted as containing every subsequent manuscript revision or reconstructed analysis. Additional revision-specific results should be identified separately when made available.

## Explainability

Gradient SHAP was used to investigate lexical and structural feature contributions, class-specific predictions, and OOD benign false alarms.

The revised manuscript includes individual explanations generated using a reconstructed FedAvg model under the Medium Non-IID configuration with seed 42. Historical performance agreement does not establish parameter-level identity with the original checkpoint.

Feature attributions provide model-specific explanatory evidence and do not establish causal relationships.

## Limitations

The experimental framework supports client-local preprocessing and simulated federated learning. It does not implement differential privacy or secure aggregation and does not establish formal privacy guarantees or real-world deployment readiness.

Dataset provenance limitations, OOD performance degradation, benign false alarms, and statistical uncertainty should be considered when interpreting the results.

## Contact

**Corresponding author:** Ishtiaq Ahammad

Email: ishtiaq@nstu.edu.bd

For questions regarding the manuscript, experimental procedures, or authorised dataset access, please contact the corresponding author.
