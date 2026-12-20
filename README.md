# Comparative Analysis of Supervised Machine Learning Algorithms for Iris Species Classification

Code, figures and data for a reproducible comparison of logistic regression (LR), an RBF-kernel support vector machine (SVM) and a random forest (RF) on the Iris dataset, with Fisher's linear discriminant analysis (LDA) as an exploratory baseline.

**Author:** Md. Abu Sayed, Department of CSE, European University of Bangladesh (sayed2cse@gmail.com)

## Main results

| Protocol | LR | SVM | RF | LDA |
|---|---|---|---|---|
| Hold-out, 70/30 stratified (45 test samples) | 91.11 | 93.33 | 91.11 | 97.78 |
| 10×10-fold CV, default settings | 95.40 | 96.47 | 95.60 | 97.93 |
| Nested CV (tuned) | 96.53 | 96.07 | 95.00 | – |

Accuracy in %. No pairwise difference is statistically significant (corrected resampled *t*-test, all *p* > 0.07; Holm-adjusted *p* ≥ 0.21). Petal measurements alone give 95.5–96.4% mean accuracy, sepal measurements alone 72.4–81.2%. LDA was added after the other results were examined and is exploratory.

## Repository layout

```
data/        iris_dataset.csv        150 samples, 4 features, 3 species
src/         iris_experiments.py     all experiments and figures
             lda_baseline.py         LDA baseline and Holm adjustment
notebooks/   Iris_Colab_Notebook.ipynb
figures/     workflow, histograms, scatter matrix, correlation, box plots, confusion matrices, accuracy over 100 splits
results/     logs of the experiments
paper/       manuscript (PDF and DOCX)
docs/        literature_matrix.xlsx  literature review matrix of the 10 references
```

## Run

```bash
pip install -r requirements.txt
python src/iris_experiments.py     # writes figures/ (takes a few minutes: nested CV)
python src/lda_baseline.py
```

Or open `notebooks/Iris_Colab_Notebook.ipynb` in Google Colab and choose Runtime → Run all.

## Data

The dataset is the 150-sample Iris data distributed with scikit-learn (`sklearn.datasets.load_iris`), originally from Fisher (1936) and Anderson. Note that the *virginica* plants were collected at a different site and year than the other two species (Unwin and Kleinman, *Significance*, 2021), so species differences are partly confounded with sampling origin.

## Limitations

One small, well-separated dataset; no external validation; the results should not be generalized to other problems.

## Reproducibility notes

Random seeds are fixed (`random_state=42`; splits 0–99 for the repeated hold-out). Results were produced with Python 3.13, scikit-learn 1.9.1, NumPy 2.5.3, pandas 3.0.5, SciPy 1.18.1. Other versions may differ slightly.

## License

Code: MIT (see `LICENSE`). The Iris data are a classical public dataset. Please check the target venue's policy before reusing the manuscript.
