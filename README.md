# How Kernel Choice Changes SVM Decision Boundaries

**MLNN Tutorial — University of Hertfordshire 2025**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange.svg)](https://scikit-learn.org/)

---

## Overview

This tutorial demonstrates how kernel choice fundamentally changes the shape of an SVM decision boundary — from a straight line, to a perfect circle, to any smooth manifold in infinite dimensions.

**Technique:** Support Vector Machines — Kernel Functions  
**Dataset:** Wisconsin Diagnostic Breast Cancer (569 samples, 30 features)  
**Difficulty:** Advanced — includes beyond-course content (composite kernels, kernel alignment)

---

## What You Will Learn

- The SVM dual formulation and why dot products are the key
- The four standard kernels: Linear, Polynomial, RBF, Sigmoid
- **The kernel trick** — why RBF operates in ℝ^∞ but costs only O(d)
- **Mercer's theorem** — what makes a function a valid kernel
- How **C** and **γ** control the bias-variance tradeoff
- How to build **composite kernels** using the sum and product rules
- **Kernel alignment** — fast screening before expensive grid search
- Real-world results on the Wisconsin Breast Cancer dataset

---

## Repository Contents

```
svm-kernels-tutorial/
├── svm_kernels_tutorial.ipynb   ← Full Jupyter notebook (runnable)
├── SVM_Kernels_Tutorial.docx    ← Tutorial document (Word)
├── figures/                     ← All generated figures (PNG, 180 dpi)
│   ├── fig1_four_kernels_circles.png
│   ├── fig2_kernel_trick.png
│   ├── fig3_C_gamma_moons.png
│   ├── fig4_breast_cancer.png
│   └── fig5_flowchart.png
├── README.md
└── LICENSE
```

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/svm-kernels-tutorial.git
cd svm-kernels-tutorial
```

### 2. Install dependencies

```bash
pip install numpy matplotlib scikit-learn notebook
```

### 3. Run the notebook

```bash
jupyter notebook svm_kernels_tutorial.ipynb
```

Run all cells in order. All figures will be saved to `figures/`. Expected runtime: ~2 minutes (cross-validation on the breast cancer dataset).

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `numpy` | ≥ 1.21 | Numerical computation |
| `matplotlib` | ≥ 3.5 | Figure generation |
| `scikit-learn` | ≥ 1.0 | SVM, datasets, cross-validation |
| `notebook` | ≥ 6.0 | Running the Jupyter notebook |

All packages are available via pip and conda. No GPU required.

---

## Key Results

| Kernel | Two-Circles Toy | Wisconsin Breast Cancer (5-fold CV) |
|--------|----------------|--------------------------------------|
| Linear | 56% | **97.4%** |
| Polynomial (d=3) | 60% | 90.5% |
| RBF ⭐ | **100%** | **97.7%** |
| Sigmoid | 61% | 95.4% |

**Key insight:** On well-structured tabular data with proper scaling, linear and RBF kernels perform comparably. RBF dominates on non-linearly separable toy problems. Always scale features first.

---

## Figures

All figures use the **Okabe-Ito colourblind-safe palette** with both colour and shape encoding:
- ● circles = Class 0
- ■ squares = Class 1
- Glowing rings = support vectors

| Figure | Description |
|--------|-------------|
| Fig 1 | Same dataset, four kernels — decision boundaries compared |
| Fig 2 | The kernel trick — from ℝ² to ℝ^∞ without computing φ |
| Fig 3 | Effect of C and γ hyperparameters on moons dataset |
| Fig 4 | Wisconsin Breast Cancer: accuracy comparison + C sensitivity |
| Fig 5 | Kernel selection flowchart — practical decision guide |

---

## Accessibility

This tutorial has been designed with accessibility in mind:

- **Colourblind-safe:** All figures use the Okabe-Ito palette with shape+colour dual encoding
- **Alt-text:** All figures include descriptive alt-text attributes in the Word document
- **Screen readers:** Document uses strict H1→H2→H3 heading hierarchy
- **High contrast:** Code blocks use >7:1 contrast ratio (WCAG AAA)
- **Plain language:** All mathematical notation spelled out alongside symbolic form
- **Captions:** Every figure has a detailed descriptive caption

---

## References

1. Boser, B.E., Guyon, I.M. and Vapnik, V.N. (1992) 'A training algorithm for optimal margin classifiers', *Proceedings of COLT 1992*, pp. 144–152. https://doi.org/10.1145/130385.130401

2. Vapnik, V. (1995) *The Nature of Statistical Learning Theory*. New York: Springer-Verlag.

3. Schölkopf, B. and Smola, A.J. (2002) *Learning with Kernels*. Cambridge: MIT Press.

4. Cristianini, N. et al. (2001) 'On kernel-target alignment', *NeurIPS 14*. https://proceedings.neurips.cc/paper/2001/hash/1f71e393b3809197ed66df836fe833e5-Abstract.html

5. Hsu, C.W., Chang, C.C. and Lin, C.J. (2003) 'A practical guide to support vector classification', *Technical Report, NTU*. https://www.csie.ntu.edu.tw/~cjlin/papers/guide/guide.pdf

6. Wolberg, W.H., Street, W.N. and Mangasarian, O.L. (1995) 'Image analysis and machine learning for automatic breast cancer diagnosis', *Analytical and Quantitative Cytology and Histology*, 17(6), pp. 379–387.

7. Scikit-learn developers (2024) *sklearn.svm.SVC documentation*. https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html

---

## Licence

This project is licensed under the **MIT Licence** — see [LICENSE](LICENSE) for full terms.

You are free to use, copy, modify, and distribute this tutorial and code for any purpose, including commercial use, with attribution.

---

*University of Hertfordshire · MLNN Assignment 2025*
