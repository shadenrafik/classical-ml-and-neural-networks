# Classical Machine Learning & Neural Networks

A collaborative academic ML project at Alexandria University, implementing and evaluating statistical classifiers, neural networks, and ensemble methods across benchmark datasets.

## My contribution — Shaden Rafik (Part D)

- Extended the team's decision-tree implementation with weighted entropy, information gain, weighted leaves and random feature subsampling.
- Implemented Random Forest with bootstrap sampling and out-of-bag accuracy, and AdaBoost with weighted weak learners.
- Evaluated estimator count, bagging versus random feature sampling, OOB versus validation accuracy, weak-learner depth, label noise robustness and feature importance.
- Compared the custom models with scikit-learn and evaluated held-out Titanic test data using accuracy, precision, recall, F1 and confusion matrices.

## Recorded Titanic test results

| Model | Accuracy | F1 (survived) |
| --- | ---: | ---: |
| Single decision tree | 68.66% | 0.5714 |
| **Random Forest** | **75.37%** | 0.6598 |
| AdaBoost | 73.88% | 0.6789 |

![Final held-out test comparison from the original notebook](ensemble_test_comparison.png)

Random Forest had the best test accuracy; AdaBoost had the best F1 for the survived class in this comparison.

## Full team project scope

| Section | Dataset / focus |
| --- | --- |
| A — Decision trees from scratch | Mushroom |
| B — Discrete Naive Bayes | Adult Income |
| C — Feedforward neural networks | MNIST |
| D — Bagging and boosting | Titanic |
| E — CNN bonus | MNIST |

This repository contains the full team notebook, not a solo project. My work is Part D, which builds on the team's custom decision tree in Part A. Other sections remain credited to the team.

## Explore or reproduce

1. Open [the complete executed notebook](classical_ml_and_neural_networks.ipynb) to review implementations, visualizations and original outputs.
2. With Python 3, install the required packages and launch Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter lab
   ```

3. Run the cells in order. Dataset sources and download steps are included; an internet connection is required for the initial downloads. Neural-network training may take time, and saved model checkpoints are excluded from source control.

The reported metrics are from the supplied executed notebook; the entire workflow has not been rerun for this portfolio upload.
