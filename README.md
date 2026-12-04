# Deep Learning Assignment 01 — Fashion-MNIST

## Group Members

| Name             | Roll No  |
| ---------------- | -------- |
| Taha Saleem      | 23F-0517 |
| Amna Noor Khan   | 23F-0811 |

## Overview

This repository contains the complete implementation and experiments for **Deep Learning Assignment 01** using the **Fashion-MNIST** dataset.

The notebook covers:

* Backpropagation implemented from scratch using NumPy
* Gradient verification
* Baseline neural-network model
* Activation-function comparison
* Loss-function comparison
* Optimizer comparison
* Overfitting demonstration
* Regularisation experiments
* Hyperparameter tuning using 5-fold cross-validation
* Final model training and evaluation

## Dataset

The experiments use the **Fashion-MNIST** dataset in CSV format:

* `fashion-mnist_train.csv`
* `fashion-mnist_test.csv`

The notebook loads the dataset from the Kaggle Fashion-MNIST dataset path:

```text
/kaggle/input/datasets/zalando-research/fashionmnist
```

The dataset contains:

* 60,000 training samples
* 10,000 test samples
* 784 pixel features per image
* 10 output classes

The training data is split into:

* Training: 48,000 samples
* Validation: 12,000 samples
* Test: 10,000 samples

The test set is kept untouched until final evaluation.

## Environment

The notebook was executed on **Kaggle** using GPU acceleration. The recorded run detected **two Tesla T4 GPUs**.

### Main libraries

```text
Python
NumPy
Pandas
TensorFlow / Keras
PyTorch
Scikit-learn
Matplotlib
Seaborn
```

## How to Reproduce the Results

### 1. Open Kaggle

Create or open a Kaggle Notebook:

https://www.kaggle.com/code

### 2. Enable GPU

In the notebook settings, enable GPU acceleration.

The recorded experiment used:

```text
Tesla T4 x2
```

### 3. Add the dataset

Add the **Fashion-MNIST** dataset used in the notebook as an input dataset.

The notebook expects the dataset to be available at:

```text
/kaggle/input/datasets/zalando-research/fashionmnist
```

### 4. Upload the notebook

Upload:

```text
DL_Ass01_23F_0517 & 0811.ipynb
```

### 5. Run the notebook

Run all cells from top to bottom.

The notebook uses a fixed random seed:

```python
GLOBAL_SEED = 42
```

This is used to improve reproducibility.

### 6. Final model configuration

The final model is a fully connected neural network with:

| Parameter         | Configuration                    |
| ----------------- | -------------------------------- |
| Input size        | 784                              |
| Hidden layers     | 2                                |
| Hidden width      | 256 units per layer              |
| Activation        | ReLU                             |
| Output layer      | 10 classes                       |
| Output activation | Softmax                          |
| Optimizer         | Adam                             |
| Learning rate     | 0.0005                           |
| Dropout           | 0.6                              |
| Batch size        | 128                              |
| Epochs            | 50                               |
| Loss              | Sparse Categorical Cross-Entropy |

The learning rate and hidden width were selected from the hyperparameter cross-validation results. The final model uses dropout **0.6**, which was selected from the regularisation study.

## Final Results

The final model achieved:

| Metric          |     Result |
| --------------- | ---------: |
| Test Accuracy   | **89.04%** |
| Macro Precision | **88.96%** |
| Macro Recall    | **89.04%** |
| Macro F1        | **88.92%** |

The final tuned model improved over the ReLU baseline:

```text
Baseline ReLU Test Accuracy: 87.15%
Final Test Accuracy:         89.04%
Improvement:                 +1.89 percentage points
```

## Most Significant Change

The regularisation study found that **dropout with a rate of 0.6** produced the largest reduction in the generalisation gap.

At dropout = 0.6:

* Generalisation gap decreased from approximately **0.1742** to **0.0334**
* This represents approximately an **81% reduction** in the gap

The experiment therefore demonstrated that strong dropout was the most effective single regularisation change for reducing overfitting in this setup.

## Repository Contents

```text
deep-learning-assignment-01-fashion-mnist/
│
├── DL_Ass01_23F_0517 & 0811.ipynb
└── README.md
```

## Notes

The notebook contains both scratch implementations and Keras-based experiments. The final reported test score comes from the final tuned Keras model evaluated on the untouched Fashion-MNIST test set.

For exact reproducibility, use the same dataset, Kaggle environment, random seed (`42`), model configuration, and training procedure described above.
