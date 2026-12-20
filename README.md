# TCGA-BRCA PAM50 Molecular Subtype Classification

An ensemble learning framework for classifying breast cancer
molecular subtypes using gene expression data.

## Dataset
- Samples: 844
- Gene expression features: 20,530
- Classes: Basal, Her2, LumA, LumB, Normal
- Source: [TCGA-BRCA HiSeq](https://huggingface.co/datasets/rtemis/tcga-brca-hiseq)

## Methodology
- Data quality assessment and preprocessing
- Eight baseline machine learning algorithms
- Bagging, Boosting, and Stacking
- Hyperparameter optimization and nested cross-validation
- SHAP feature importance and robustness analysis

## Key Results

The linear SVM was selected based on cross-validation performance.

| Metric | Held-out Test |
|--------|---------------|
| Accuracy | 86.98% |
| Macro Precision | 90.46% |
| Macro Recall | 77.38% |
| Macro F1 | 81.22% |
| ROC-AUC (OVR) | 97.95% |

The model correctly classified 147 of 169 held-out samples.

## Repository Structure
- `notebooks/` — Jupyter notebook
- `reports/` — Final research report
-   [Read the final research report (PDF)](reports/TCGA_BRCA_PAM50_Complete_Report.pdf)
- `results/` — Evaluation metrics
- `figures/` — Result visualizations

## Confusion Matrix
![SVM Confusion Matrix](figures/SVM_Confusion_Matrix.png)

## SHAP Feature Importance
![Top 20 Genes](figures/SHAP_Top20_Genes.png)

## Limitations
The dataset is imbalanced, and the held-out test set contains
only five Normal samples. Removing the 49 available PAM50 genes
did not change class predictions, but correlated features may
still reflect the information used to define the labels.

## Author
Fatemeh Babaei
