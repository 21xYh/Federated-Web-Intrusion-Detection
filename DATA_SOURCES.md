# Data Sources and Redistribution Status

This document describes the candidate data sources, provenance limitations, and redistribution status of the datasets used in the study.

The original merged datasets are not distributed in the current public repository because redistribution permissions for all constituent sources have not been fully established.

## Candidate Data Sources

The manuscript and original experimental notebook identify the following candidate source resources. These references do not establish the origin of every individual record.

| Manuscript reference | Resource | Historical version / collection date / record counts | Redistribution status |
|---|---|---|---|
| [40] | [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Unknown; historical commit not recovered | The original notebook records a repository-level MIT licence. The applicable historical licence and third-party material require verification before redistribution. |
| [41] | [SQL injection dataset](https://www.kaggle.com/datasets/syedsaqlainhussain/sql-injection-dataset) | Unknown | Not verified |
| [42] | [CSIC 2010 Web Application Attacks](https://www.kaggle.com/datasets/ispangler/csic-2010-web-application-attacks) | Unknown | Not verified |
| [43] | [Cross site scripting XSS dataset for Deep learning](https://www.kaggle.com/datasets/syedsaqlainhussain/cross-site-scripting-xss-dataset-for-deep-learning) | Unknown | Not verified |

## Dataset Provenance and Limitations

The manuscript records an access date of 2026-09-15. This date does not establish the original collection dates or historical dataset versions.

Exact per-source class counts, complete record-level provenance, and full OOD source and selection records could not be reconstructed from the available materials.

The OOD dataset is therefore treated as a similarity-filtered evaluation dataset rather than a demonstrated source-independent benchmark.

## Original Experimental Input Files

| Input file | Original samples | Cleaned or filtered samples |
|---|---:|---:|
| `FINAL_DATASET_SHUFFLED_FIXED.csv` | 86,516 | 86,511 |
| `OOD_FINAL_600.csv` | 600 | 516 |

Both datasets contain the columns `text`, `label`, and `attack_type`.

SHA-256 fingerprints of the original input files are documented in `config/input_fingerprints.json`. These fingerprints support file integrity verification but do not establish dataset provenance or redistribution permission.

The historical OOD sample counts at Jaccard similarity thresholds of 0.80, 0.90, and 0.95 were 484, 516, and 523, respectively.

## Dataset Availability and Redistribution

The two original dataset CSV files have been removed from the current public repository pending verification of applicable source licences and redistribution permissions.

Researchers interested in accessing the experimental datasets may contact the corresponding author. Any provision of the datasets is subject to applicable licensing conditions, redistribution permissions, and sensitive-content checks.

The source links above are provided for transparency and do not imply permission to redistribute the merged datasets.

## Reproducibility Resources

The repository contains the original experimental notebook and historical publication results archive, including experimental results, supplementary tables, statistical analyses, and explainability figures.

Full experimental reproduction requires authorised access to the corresponding input datasets.

Additional information about the required input files and dataset structure is available in [data/README.md](data/README.md).

Any future public release of the original datasets will require verification of applicable permissions, sensitive-content checks, and author approval.
