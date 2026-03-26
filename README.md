# The Gamma–C Trade-off in RBF SVM

**A Machine Learning Tutorial by NEHASRI Sanjana Pamarthi (24161450)**

## Overview

This tutorial explores how the two main hyperparameters of the Radial Basis Function (RBF) Support Vector Machine — **C** (regularisation strength) and **gamma** (kernel width) — interact to determine model performance. Through systematic experiments on the Breast Cancer Wisconsin dataset, we demonstrate:

- What each hyperparameter controls and why
- How extreme values lead to overfitting or underfitting
- How to read a validation accuracy heatmap to find the optimal region
- How support vector counts reflect model complexity
- How to use cross-validated grid search for hyperparameter selection

## Learning Objectives

1. Explain what C and gamma control in an RBF SVM
2. Predict whether a (C, gamma) combination will overfit or underfit
3. Read and interpret a validation accuracy heatmap
4. Use cross-validated grid search to find optimal hyperparameters
5. Understand the practical consequences of poor hyperparameter choice

## Repository Structure

```
svm-gamma-c-tradeoff/
├── README.md                  ← This file
├── LICENSE                    ← MIT License
├── requirements.txt           ← Python dependencies
├── notebook/
│   └── svm_gamma_c_tradeoff_tutorial.ipynb   ← Main tutorial notebook
├── data/
│   └── source_notes.md        ← Dataset source documentation
├── figures/                   ← Generated figures (created by running the notebook)
├── tutorial/
│   └── tutorial_report.docx   ← Written tutorial report (<2000 words)
└── references/
    └── bibliography.md        ← Full reference list
```

## How to Run

### Prerequisites

- Python 3.8 or later
- pip (Python package manager)

### Setup

```bash
# Clone the repository
git clone https://github.com/nehasri-sanjana/svm-gamma-c-tradeoff.git
cd svm-gamma-c-tradeoff

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook notebook/svm_gamma_c_tradeoff_tutorial.ipynb
```

### Running the Notebook

1. Open the notebook in Jupyter
2. Run all cells sequentially (Cell → Run All)
3. Figures will be saved automatically to the `figures/` directory
4. The dataset is loaded directly from scikit-learn (no manual download needed)

## Dataset

**Breast Cancer Wisconsin (Diagnostic)** — 569 samples, 30 features, binary classification (malignant vs benign). Built into scikit-learn, originally from the UCI Machine Learning Repository.

Source: https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)

## Accessibility

- Colour-blind friendly palette (seaborn-colorblind)
- Different marker shapes used alongside colours
- Alt-text provided for all figures
- Clear heading hierarchy in all documents

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## References

1. Cortes, C. and Vapnik, V. (1995) 'Support-vector networks', *Machine Learning*, 20(3), pp. 273–297.
2. Hsu, C.-W., Chang, C.-C. and Lin, C.-J. (2003) *A Practical Guide to Support Vector Classification*.
3. Pedregosa, F. et al. (2011) 'Scikit-learn: Machine Learning in Python', *JMLR*, 12, pp. 2825–2830.
4. Scikit-learn SVM Documentation: https://scikit-learn.org/stable/modules/svm.html
