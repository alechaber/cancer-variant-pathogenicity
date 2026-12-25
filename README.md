# Predicting Pathogenicity of Cancer Gene Variants

Can a stacked ensemble classify missense variants in cancer genes better than a single model? This project trains logistic regression, random forest, XGBoost and a stacked ensemble on 28,204 germline missense variants labeled in ClinVar.

**Authors:** Alec Haber and Francis Kanwanya-Nwajueboe. Final project for Machine Learning and Data Science for Bioinformatics, NYU Tandon, Fall 2026.

## Results

Performance on a held-out 20% test set:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0.947 | 0.929 | 0.920 | 0.924 | 0.985 |
| Stacked ensemble | 0.947 | 0.931 | 0.917 | 0.924 | 0.984 |
| Random forest | 0.946 | 0.925 | 0.919 | 0.922 | 0.983 |
| Logistic regression | 0.931 | 0.906 | 0.896 | 0.901 | 0.977 |

Stacking matched XGBoost but did not improve on it. gnomAD allele frequency and CADD drove most XGBoost predictions.

![SHAP summary](figures/shap_summary.png)

![ROC curves](figures/roc_curves.png)

## Data

| Source | Used for |
|---|---|
| ClinVar `variant_summary.txt.gz` (downloaded December 7, 2026) | Pathogenic and benign labels |
| COSMIC Cancer Gene Census | List of 770 cancer genes |
| dbNSFP, through the MyVariant.info API | 13 functional, conservation and population scores |

Variants are germline, GRCh38, single-nucleotide and missense, with at least one ClinVar review star. Variants of uncertain significance and conflicting classifications are excluded.

The data files are not in this repository. COSMIC requires registration, and the notebook downloads ClinVar and the dbNSFP scores itself.

## Methods

1. Filter ClinVar to labeled missense variants in Census genes and add the dbNSFP scores.
2. Leave out REVEL, ClinPred, MetaSVM and other scores whose training data may overlap ClinVar labels.
3. Split 80/20, stratified by class. Imputation and scaling are fitted inside each cross-validation fold.
4. Tune each model on F1 with 5-fold cross-validation, then stack all three with a logistic regression meta-learner.
5. Explain XGBoost with permutation importance and SHAP.

## Limitations

- ClinVar classifications use population frequency as evidence, so the allele frequency feature partly encodes the label.
- The random split puts variants from the same gene in both training and test sets. These scores do not show how the models perform on unseen genes.
- EVE scores are missing for 44% of variants.

This is a course project and is not intended for clinical use.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook cancer_variant_pathogenicity.ipynb
```

Download the Cancer Gene Census from [COSMIC](https://cancer.sanger.ac.uk/census) and put it beside the notebook with `census` in the file name. ClinVar is updated often, so a new run will give slightly different counts.

## Who did what

- **Alec Haber:** dataset construction, cleaning, exploratory analysis, permutation importance and SHAP
- **Francis Kanwanya-Nwajueboe:** train/test design, the four models, tuning and evaluation

The full contribution list and references are in the notebook.
