# TCGA-BRCA PAM50 Molecular Subtype Classification

An ensemble learning framework for classifying breast cancer molecular subtypes using gene expression data.

## Dataset

- Samples: 844
- Gene expression features: 20,530
- Classes: Basal, Her2, LumA, LumB, Normal
- Source: [TCGA-BRCA HiSeq](https://huggingface.co/datasets/rtemis/tcga-brca-hiseq)

## Methodology

- Data quality assessment and preprocessing
- Baseline machine learning algorithms
- Bagging, Boosting, and Stacking
- Hyperparameter optimization and nested cross-validation
- Statistical comparison using Friedman and Wilcoxon tests with Holm correction
- SHAP feature importance and robustness analysis

## Key Results

### Cross-Validation Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| SVM | 89.93% | 83.73% |
| Stacking | 88.74% | 83.79% |
| Logistic Regression | 88.00% | 79.46% |
| Random Forest | 89.63% | 75.02% |
| Bagging | 89.19% | 71.54% |
| Gradient Boosting | 88.44% | 70.19% |

The linear SVM achieved the highest cross-validation accuracy among the evaluated models, while Stacking achieved a slightly higher macro F1-score.

### Final SVM Held-Out Test Results

| Metric | Held-Out Test |
|---|---:|
| Accuracy | 86.98% |
| Macro Precision | 90.46% |
| Macro Recall | 77.38% |
| Macro F1 | 81.22% |
| ROC-AUC (OVR) | 97.95% |

The model correctly classified 147 of 169 held-out samples.

## Statistical Analysis

The Friedman test indicated an overall statistically significant difference among the evaluated models (p = 0.0076). However, no pairwise comparison remained statistically significant after Holm correction.

These results should be interpreted as exploratory due to the limited number of cross-validation folds.

## Robustness Analysis

The final SVM was evaluated across multiple noise levels with five repetitions per level. Prediction agreement remained at 100% for noise levels up to 0.05 and averaged 99.88% at the 0.10 noise level.

## Repository Structure

- `notebooks/` — Jupyter notebook and methodology
- `reports/` — Research reports
- `results/` — Cross-validation, test metrics, statistical tests, robustness and SHAP results
- `figures/` — Result visualizations

## Research Report

[Download the final research report (Word)](reports/TCGA_BRCA_Report_Final.docx)

## Confusion Matrix

![SVM Confusion Matrix](figures/SVM_Confusion_Matrix.png)

## SHAP Feature Importance

![Top 20 Genes](figures/SHAP_Top20_Genes.png)

## Limitations

The dataset is imbalanced, and the held-out test set contains only five Normal samples. Removing the 49 available PAM50 genes did not change class predictions, but correlated features may still reflect the information used to define the labels.

External validation on independent cohorts is required before drawing clinical conclusions.

## Project Status

The experimental workflow, nested cross-validation, held-out evaluation, statistical analysis, robustness testing, and SHAP analysis have been completed. Results and visualizations are included in the repository.

## Author

Fatemeh Babaei
