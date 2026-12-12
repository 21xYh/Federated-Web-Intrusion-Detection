Federated Web Intrusion Detection under Non-IID and Out-of-Distribution Conditions: An Empirical Evaluation with Explainability Analysis
Reproducibility resources for an empirical evaluation of centralized and federated multiclass web-attack detection under Non-IID and out-of-distribution conditions.
Authors (as listed in manuscript): Yaqub Hossen, Ishtiaq Ahammad, and Md. Ashikur Rahman Khan.
Release status: Research reproducibility resources accompanying the revised manuscript. Public redistribution of the compiled datasets remains subject to the permissions of the original data sources. End-to-end reproducibility has not been independently verified.
Contents
`data/`: two original raw CSV inputs (not cleaned datasets).
`notebooks/IDS_Experiments.ipynb`: original 73-cell Kaggle notebook, including saved outputs, unchanged.
`notebooks/IDS_Experiments_Local_Candidate.ipynb`: path-adapted candidate with cleared outputs. Python syntax checked, not executed end-to-end.
`results/FINAL_Complete_Publication.zip`: original publication export, 168 entries; ZIP integrity checked.
`config/input_fingerprints.json`: verified raw dataset SHA-256 fingerprints and counts.
`requirements.txt`: recorded core environment versions plus unpinned ancillary dependencies; not a validated environment lock.
`DATA_SOURCES.md`: known sources, unresolved provenance and release conditions.
Experimental design
Classes: Benign=0, XSS=1, SQLi=2, LFI=3. Main seeds: 42, 123, 2026. Group-aware train/validation/test ratio: 70/10/20. Main Jaccard threshold: 0.90. Character 3–4 gram hashing (5,000 buckets) plus three structural features. FedAvg and FedProx use five clients and Dirichlet alpha 10, 1, 0.1. Scalability includes preliminary 50/120-client runs and revised 5/120-client batch-16 experiments. See the notebook for exact settings. No formal privacy guarantee is claimed. Additional class-specific Gradient SHAP waterfall explanations were generated for four distinct and correctly classified ID test samples representing Benign, XSS, SQLi, and LFI, using FedAvg under Medium Non-IID conditions (seed 42). These explanations are presented in a combined four-panel figure in the revised manuscript (Figure 14).
Environment 
Historical Kaggle environment: Python 3.13.16, PyTorch 2.11.0+cu130, CUDA 13.0, Tesla T4 GPU (14.56 GiB reported). Phase 0.3 recorded core library versions in `requirements.txt`. Select a compatible PyTorch build and GPU driver for your machine; the CPU or different GPU build may produce different runtimes and results.
Reproduction instructions (candidate)
Obtain authorized access to the required input datasets and prepare a local workspace. Start Jupyter from the repository root.
Set up a compatible Python environment and install the dependencies in `requirements.txt`; the exact CUDA build must be selected separately if needed.
Open `notebooks/IDS_Experiments_Local_Candidate.ipynb`. Run phases 0–3 in order to regenerate audit files, cleaned data, group assignments, split manifests and preliminary results in `working/IDS_REVISION/`. The historical notebook's backup-discovery step is replaced; recovery reads newly generated local files. External source metadata retrieval may require network access.
Continue in order through phases 4–10 and 12, checking intermediate assertions. Historical backup/export and pilot cells may be time- and disk-intensive. Do not treat a run as reproduced until all assertions and result comparisons pass.
Compare generated outputs against the historical publication ZIP; keep original archived results separate from newly generated results.
For Kaggle, use the original notebook and attach the raw CSVs under their exact filenames. The historical recovery cell requires a Phase 0–3 backup mounted at the recorded path; this package does not contain that backup. If using a fresh run, regenerate the files rather than assuming that the publication ZIP is a recovery backup.
What is still missing
The package contains raw inputs and historical aggregate results, not the actual cleaned Parquet files, per-record split manifests, complete model checkpoints, or full environment lock. Exact regeneration and full numerical reproduction have not been tested. The publication ZIP contains selected ROC/PR evidence, not a guarantee of complete multiclass score reporting. Dataset redistribution permissions and complete sample-level provenance remain unresolved. Availability of the source code does not imply permission to redistribute third-party datasets.
Reproducibility and release considerations
Review notebook code and saved outputs for secrets, private paths and sensitive content.
Verify data and output redistribution rights; obtain coauthor approval and choose an appropriate code license. No new license is granted for third-party datasets or other third-party materials.
Validate the fresh-run candidate, export cleaned inputs and split manifests if permitted, and compare results.
Cite the actual accessible repository version in the manuscript. Only materials with confirmed redistribution rights should be made public.
