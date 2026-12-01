# Fundamentals of machine learning 2026 Fork
## The course is held at FEI, VSB-TU Ostrava 

Original course material by and [Jan Platoš](https://github.com/jplatos/VSB-FEI-Fundamentals-of-Machine-Learning) and [Radek Svoboda](https://github.com/rasvob/EFREI-Introduction-to-Machine-Learning).

# 📊 Exercises
## Exercise 1
The aim of the exercise is to get an overview of the basic capabilities of the Pandas, Matplotlib and Seaborn libraries and be able to setup a Python Virtual Enviroment (`venv`)

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_01.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_01.ipynb)

## Exercise 2
The second exercise turns to inspecting and cleaning a raw dataset: distinguishing numerical, categorical and ordinal variables, converting data types, dropping redundant columns, and detecting and handling missing values with several strategies. It also covers choosing the right plot for a given question and using histograms, boxplots and the IQR to spot skewed distributions and outliers.

**Two variants of this exercise are available. The Guided overview walks through variable types, data cleaning and missing-value handling step by step on the Titanic dataset, using histograms and boxplots to flag outliers — the better starting point if you are new to exploratory analysis. The Active learning variant covers the same statistical ground — summary statistics, skewness, ordinal vs. continuous variables, missing-value interpretation, plot selection, correlation and outlier investigation — on a house-prices dataset, but asks you to predict, verify and interpret at each step rather than only run the cells, with guided pair-work activities. Pick one — they are alternatives, not a sequence.**

### Active learning

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_02.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_02.ipynb)

### Guided version

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_02_overview.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_02_overview.ipynb)

## Exercise 3
The third exercise puts Lecture 3 into practice: computing distances between records, seeing how feature scaling reshapes those distances, fitting K-Means and reading its centroids, and choosing a number of clusters with inertia and the silhouette score. A transfer task then asks you to repeat the full pipeline independently on a country-level dataset.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_03.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_03.ipynb)

## Exercise 4
The fourth exercise asks what to do when clusters are not compact, spherical groups around a centroid. K-means, agglomerative clustering and DBSCAN are run on datasets with different geometry; you read a dendrogram, see how the linkage criterion and the cut change the result, and study how `eps` and a nearest-neighbour distance plot drive DBSCAN, including core, border and noise points. The methods are then compared systematically and applied to the wine measurements, ending in a short method-selection memo.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_04.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_04.ipynb)

## Exercise 5
The fifth exercise opens up linear regression: a line, its predictions and its errors, one gradient-descent step written yourself, and the effect of a learning rate that is too small, useful or unstable. Your NumPy model is checked against scikit-learn on the diabetes data, and logistic regression is then applied to an imbalanced classification problem where accuracy alone is misleading. The decision threshold is shown to change the errors rather than the probabilities, and you choose one for a stated purpose.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_05.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_05.ipynb)

## Exercise 6
The sixth exercise builds a decision tree from first principles: what impurity measures, how to find the best split on a tiny dataset by comparing every possible boundary, and how a tree carves the feature space into axis-aligned regions. On breast-cancer diagnosis data, you diagnose underfitting and overfitting and select a defensible single tree. You then see how combining many trees reduces variance and compare two ensembles through their confusion matrices. Feature importance is treated as evidence about a fitted model, not as causality.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_06.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_06.ipynb)

## Exercise 7
The seventh exercise contrasts boosting with the parallel trees of Exercise 6: each new small model focuses on what the current ensemble still gets wrong. You start with a single residual update fitted by a decision stump, see how repeating it builds an additive model, and study how the learning rate and the number of trees must be considered together. On breast-cancer data you compare boosting by more than accuracy, choose the number of stages from the validation loss, audit the final model once on the test set, and meet an optimised implementation with early stopping.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_07.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_07.ipynb)

## Exercise 8
The eighth exercise starts with PCA as a direction of maximum variance on a correlated 2D cloud, then projects and reconstructs it. On the wine data you see how scaling changes what PCA finds. On handwritten digits you choose a number of components from cumulative explained variance and from reconstruction quality. TruncatedSVD uncovers latent themes in a sparse bag-of-words matrix, and PCA is compared with t-SNE and optionally UMAP across several perplexities, with trustworthiness used to check what a 2D plot can and cannot support. The exercise ends by fitting PCA inside a leakage-safe pipeline.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_08.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_08.ipynb)

## Exercise 9
The ninth exercise asks how to design, run, inspect and defend a hyperparameter search without leaking information from the test set. Using an SVM on breast-cancer data, it separates model parameters from hyperparameters and builds intuition for `C`, `gamma` and the kernel. It then introduces Optuna's trial, objective, study and sampler. You run a seeded TPE study on cross-validated ROC-AUC, inspect the whole study rather than only the winner, and compare TPE with random search under the same budget. Finally you refit the chosen configuration and evaluate it once on the held-out test set.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_09.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_09.ipynb)

## Exercise 10
The tenth exercise builds a neural network from its pieces before comparing it with a library implementation. You see why a single perceptron solves AND but not XOR, and how a hidden layer with a nonlinear activation changes that. You trace a forward pass by matrix shape, debug a deliberate shape error, and derive backpropagation for sigmoid output with binary cross-entropy, verifying one gradient numerically. A small NumPy MLP is trained on XOR and then on the two-moons data, and the exercise closes by treating network capacity as a modelling choice and selecting a model rather than just adding layers.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_10.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_10.ipynb)

## Exercise 11
The eleventh exercise treats regression as a complete modelling task rather than "classification with continuous labels". You match MAE, RMSE, MAPE and R² to the questions they answer, compare one-feature and multivariable linear regression, and read residual plots instead of relying on a single score. Ridge and Lasso are explained through their coefficients and the need for scaled features, and regression versions of Random Forest and histogram gradient boosting are added. All models are compared under one cross-validation protocol on the Petrol Consumption, Diabetes and House Prices datasets, and the exercise closes by judging the effect of a log-transformed target, ending in a three-dataset regression memo.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_11.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-Fundamentals-of-Machine-Learning-2026-Fork/blob/main/fml_11.ipynb)

## How to create a Python Virtual Enviroment named `venv`
### Create `venv`
```
python -m venv venv
```

### Activate `venv`

* Activate `venv` in **Windows**
```
.\venv\Scripts\Activate.ps1
```

* Activate `venv` in **Linux**
```
source venv/bin/activate
```


### Intall python packages

```
pip install jupyter "jupyterlab>=3" "ipywidgets>=7.6"
pip install pandas matplotlib requests seaborn scipy scikit-learn
```

### 🚀 Run Jupyter lab

```
jupyter lab
```
