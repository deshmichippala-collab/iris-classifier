# Iris Flower Classifier: Your First ML Model

A first classification project: train k-nearest neighbours and a decision tree on the Iris dataset and compare them with a "most frequent class" baseline.

## How to run

**Google Colab (easiest):** go to colab.research.google.com → File → Upload notebook → choose `iris_classifier.ipynb` → Runtime → Run all.

**Locally:**
```bash
pip install scikit-learn pandas matplotlib seaborn jupyter
jupyter notebook iris_classifier.ipynb
```
Then Run → Run All Cells. No data download is needed; the dataset ships with scikit-learn.

## What the notebook does

1. Loads Iris with `sklearn.datasets.load_iris`
2. Prints shape, species counts and summary statistics; plots petal length vs petal width coloured by species
3. Splits 80/20 (`random_state=42`, stratified), so 120 train / 30 test
4. Baseline: `DummyClassifier(strategy="most_frequent")`
5. Trains k-NN (k=5) and a decision tree (max_depth=3); shows a confusion matrix for each
6. Short written conclusion on which model to choose

The test set is only used for evaluation, never for fitting.

## Results (30 test samples)

| Model | Test accuracy | Mistakes |
|---|---|---|
| Baseline (most frequent class) | 0.333 | 20 / 30 |
| k-NN (k=5) | 1.000 | 0 / 30 |
| Decision tree (max_depth=3) | 0.967 | 1 / 30 (versicolor → virginica) |

## Conclusion

k-NN is my pick: it scored perfectly on the test set while the tree made one versicolor/virginica error, and both far exceed the 33% baseline. With only 30 test samples the gap is a single flower, so cross-validation would be needed to claim a real difference. The tree is the better choice if explainability matters more.

## Files

- `iris_classifier.ipynb`: the notebook, saved with outputs
- `README.md`: this file
