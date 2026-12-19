# Lab 03 – Beyond the Perceptron

**Student:** Tanala Phanendra  
**University Roll Number:** CB.SC.P2CSE6029  
**Course:** 26CS738 – Deep Learning | M.Tech. CSE

## Aim

Study the classical Perceptron, linear decision boundaries, convergence behaviour, XOR, robustness, and framework differences through controlled experiments.

## Submission Contents

- `Lab_03.ipynb` – implementations, experiments, visualisations, metrics, and discussion for the laboratory tasks.
- `README.md` – overview of the methodology, experiments, and results.

## Methodology

The notebook uses a reproducible synthetic two-dimensional dataset with a stratified 75/25 train-test split and random seed 42. Binary labels are represented as -1 and +1.

Three implementations are included:

- **Scikit-learn:** `Perceptron.partial_fit`, with sample order and stopping criteria controlled by the experiment.
- **TensorFlow/Keras:** a single linear `Dense` unit with a custom loop implementing the classical Perceptron weight and bias updates.
- **PyTorch:** a `torch.nn.Linear` layer with parameter updates implementing the same classical rule.

The implementations use a shared setup for the baseline comparison, including the data split, label convention, zero initialisation, learning rate, sample order, and stopping criterion.

## Experiments

The notebook covers:

1. Classical Perceptron implementation and baseline evaluation.
2. Decision-boundary visualisation and the effect of initialisation, learning rate, sample order, and feature scaling.
3. The XOR challenge, including a product-feature transformation using `x1 * x2`.
4. Robustness and convergence on clear, small-margin, noisy/overlapping, unequal-scale, and imbalanced datasets.
5. Multiclass One-vs-Rest classification.
6. Reproducibility and framework comparison.

## Results

The following results are from the executed Scikit-learn and PyTorch experiments:

| Experiment | Result | Observation |
|---|---:|---|
| Clear separation | 100% test accuracy | Converged in 1 pass |
| Small margin, raw features | 100% test accuracy | Converged in 8 passes |
| Small margin, standardised features | 100% test accuracy | Converged in 1 pass |
| Standard XOR | 50% training accuracy | Did not converge within 30 passes |
| XOR with product feature | 100% training accuracy | The transformed data became linearly separable |
| Noisy/overlapping, raw features | 46.67% test accuracy | Did not converge within 30 passes |
| Unequal feature scales, raw | 100% test accuracy | Converged in 2 passes |
| Imbalanced, standardised | 93.33% test accuracy | Positive-class recall was 33.33%; F1-score was 50% |
| Multiclass, compact dataset | 100% accuracy | One-vs-Rest classification |
| Multiclass, overlapping dataset | 79.41% accuracy | Class overlap reduced performance |

The XOR accuracy is measured on all four XOR observations because this is a representational-capacity experiment. The other binary experiment accuracies are held-out test results. The class-imbalance experiment shows why accuracy should be considered alongside precision, recall, and F1-score: an always-negative baseline achieved 90% accuracy while having zero positive-class recall and F1-score.

## Framework Comparison

In the executed baseline experiments, Scikit-learn and PyTorch both achieved 100% test accuracy, with identical predictions and matching learned parameters: weights approximately `[0.31891, -0.04372]` and bias `0.0`. Both converged in one pass. Repeated runs with the same configuration reproduced the same parameters and predictions.

The TensorFlow/Keras implementation is included and follows the classical Perceptron update rule. TensorFlow was not installed in the execution environment, so TensorFlow/Keras experiment results are not available in the notebook outputs. The reported framework results therefore cover Scikit-learn and PyTorch only.

## Execution Environment

- Python 3.13.5
- Scikit-learn 1.8.0
- PyTorch 2.10.0+cpu
- TensorFlow: not installed in the execution environment
- NumPy, Pandas, and Matplotlib

The notebook uses synthetic data and does not require an external dataset.

## Responsible Use of AI

ChatGPT was used for assistance with implementation, experiment design, debugging, notebook preparation, and explanations. The Scikit-learn and PyTorch notebook outputs were executed in the available environment. The TensorFlow/Keras implementation is included, but its execution was not validated because TensorFlow was unavailable. The code, mathematical reasoning, experimental setup, and reported findings are disclosed in the notebook and this README.
