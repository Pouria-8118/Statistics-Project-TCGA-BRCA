# Tumour Proliferation and Receptor Status in TCGA-BRCA

Individual statistics project on TCGA-BRCA (clinical and RNA-Seq data from the NCI Genomic Data Commons, open-access files).

> **Status:** Phase 3 (statistical inference).

This project follows **Path B (TCGA-BRCA: Clinical + RNA-Seq)**, combining patient-level clinical and RNA-Seq data.

## Statistical question

Among TCGA-BRCA breast cancer patients, does adding RNA-derived molecular information (a luminal-program score and *ERBB2* expression) to clinical information (ER, PR and HER2 status and age) explain additional variation in tumour proliferation, measured as a 17-gene expression score? The full project definition is in [`PROJECT_CARD.md`](PROJECT_CARD.md).

![Data flow from downloaded files to the analytic cohort](figures/phase1/04_fig1_data_flow.png)

## Data

| Item | Value |
|---|---|
| RNA-Seq files (STAR - Counts, GENCODE v36) | 1,111 |
| Patients with RNA (one file selected per patient) | 1,095 |
| Patients with clinical data | 1,098 |
| Analytic cohort (RNA, ER, PR, HER2 and age available) | 940 |

The unit of analysis is the patient. Raw data are not included in this repository; sources, files and rebuilding steps are in [`data/README.md`](data/README.md).

![Proliferation score by receptor group](figures/phase1/04_fig5_prolif_by_group.png)

![Probability of high proliferation within clinical group, by molecular group](figures/phase2/05_prob_high_prolif_two_way.png)

![Relation with the proliferation score within receptor groups](figures/phase2/07_relations_within_groups.png)

![Group means of the proliferation score, quantile-quantile plot and Tukey intervals across receptor subtypes](figures/phase3/11_anova.png)

## Repository structure

```text
data/
  metadata/       GDC manifest and sample sheet
  raw/            GDC downloads (not tracked)
  processed/      tables produced by the notebooks (not tracked)
figures/
  phase1/         figures from notebooks 01-04
  phase2/         figures from notebooks 05-07
  phase3/         figures from notebooks 08-12
notebooks/
  phase1/         notebooks 01-04
  phase2/         notebooks 05-07
  phase3/         notebooks 08-12
  exports/        HTML exports of the executed notebooks, by phase
reports/          phase reports (PDF)
PROJECT_CARD.md   project definition
requirements.txt  Python dependencies
```

## Notebooks

| Notebook | Content |
|---|---|
| `01_data_inventory_id_mapping` | Data inventory, RNA-to-patient mapping, one RNA file per patient |
| `02_clinical_audit_receptors` | Clinical audit and ER/PR/HER2 status |
| `03_rna_extraction_molecular_audit` | RNA extraction, quality checks, proliferation and luminal scores |
| `04_integration_descriptives_final_question` | Data flow, included vs excluded patients, descriptive analysis |
| `05_events_conditional_probability` | Events, joint and conditional probabilities, independence, Bayes' rule |
| `06_distributions_binomial_moments` | Distributions, normal check, binomial model, expectation and variance |
| `07_covariance_relationships` | Covariance and correlation, overall and within receptor groups |
| `08_estimation_sampling_ci` | Pre-specified inference plan, estimators, sampling distribution, confidence intervals and their coverage |
| `09_bootstrap_site_sensitivity` | Patient-level bootstrap (percentile and BCa) against standard intervals, cluster bootstrap by tissue source site |
| `10_two_group_comparisons` | ER-negative vs ER-positive and HER2-positive vs HER2-negative: Welch and Mann-Whitney tests, effect sizes, proportions |
| `11_anova_receptor_subtypes` | One-way ANOVA across three receptor subtypes, assumption checks, Welch ANOVA, Kruskal-Wallis, Tukey |
| `12_multiple_testing_results` | 22 pre-specified genes with Benjamini-Hochberg, permutation experiment, table of all phase 3 results |

## Reproducing

```bash
pip install -r requirements.txt
jupyter notebook notebooks/phase1/   # then notebooks/phase2/ and notebooks/phase3/
```

Place the GDC downloads in `data/raw/` as described in [`data/README.md`](data/README.md) and run the notebooks 01 to 04 in order. Notebooks 05 to 11 read only `data/processed/analysis_table.csv`, written by notebook 04. Notebook 12 also reads `data/processed/molecular_patient.csv` (notebook 03) and the result tables of notebooks 08 to 11, so notebooks 08 to 12 are run in order. Notebook 01 queries the GDC API only if its aliquot cache is missing; notebook 03 reads all 1,095 selected RNA files on its first run.

## References

- Grossman RL et al. Toward a shared vision for cancer genomic data. *N Engl J Med*. 2016;375:1109–1112. [DOI](https://doi.org/10.1056/NEJMp1607591)
- TCGA Research Network. Comprehensive molecular portraits of human breast tumours. *Nature*. 2012;490:61–70. [DOI](https://doi.org/10.1038/nature11412)
- GDC: <https://portal.gdc.cancer.gov>