# Dataset Availability

Two datasets were used in this study:

| Dataset | Original Samples | Samples After Cleaning and Filtering |
|---|---:|---:|
| Primary dataset | 86,516 | 86,511 |
| Out-of-Distribution (OOD) dataset | 600 | 516 |

## Required Input Files

The experimental notebook expects the following input files:

- `FINAL_DATASET_SHUFFLED_FIXED.csv`
- `OOD_FINAL_600.csv`

Both datasets contain three columns:

- `text`: Original web-request payload
- `label`: Numerical class identifier
- `attack_type`: Corresponding class name

## Class Mapping

| Label | Class |
|---|---|
| 0 | Benign |
| 1 | XSS |
| 2 | SQLi |
| 3 | LFI |

## Redistribution Restrictions

The original datasets are not included in the current public repository because redistribution permissions for all constituent data sources have not been fully established. Complete sample-level source attribution could not be reconstructed from the original compilation records.

Researchers interested in accessing the datasets may contact the corresponding author. Any data sharing is subject to applicable source licences and redistribution permissions.

## Reproducibility

The experimental notebook documents the preprocessing procedures, similarity-aware dataset partitioning, model training, evaluation, statistical validation, and explainability analyses.

The original experiments used random seeds 42, 123, and 2026, with a primary Jaccard similarity threshold of 0.90.

Full experimental reproduction requires authorised access to the corresponding input datasets.

For further information, see [DATA_SOURCES.md](../DATA_SOURCES.md).
