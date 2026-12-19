# Lab 03 – Beyond the Perceptron

**Name:** Tanala Phanendra  
**Roll number:** CB.SC.P2CSE26029  
**Course:** 26CS738 – Deep Learning | M.Tech. CSE

## Aim
Study the classical Perceptron, linear decision boundaries, convergence, XOR, robustness and framework differences.

## Files
- `Lab_03.ipynb`: implementations, experiments, plots, metrics and discussion for Tasks 1–6.
- `README.md`: overview, results and execution instructions.

## How to run
Use a Python environment with TensorFlow, PyTorch, Scikit-learn, NumPy, Pandas, Matplotlib and Jupyter. A Python 3.11 or 3.12 environment is a practical choice for dependency compatibility. Install dependencies with `python -m pip install numpy pandas matplotlib scikit-learn tensorflow torch notebook ipykernel`. Open `Lab_03.ipynb`, select the environment's kernel, restart the kernel and run all cells. Save the notebook with its outputs. No external datasets are needed.

## Experiments
The notebook uses a reproducible synthetic two-dimensional dataset, a stratified 75/25 split and seed 42. Binary labels are -1 and +1. Scikit-learn uses `Perceptron.partial_fit`; TensorFlow/Keras and PyTorch use custom loops that update a single linear layer when the signed margin is nonpositive. The experiments change initialization, learning rate, epoch limit, sample order and feature scaling. The XOR, robustness, multiclass and reproducibility investigations are also included.

## Initial measured results
The following results were generated using Scikit-learn and PyTorch. TensorFlow code is included but its execution was not validated in the initial environment because the library was unavailable. Complete the TensorFlow run and review the regenerated results before submitting.

| Experiment | Accuracy (both executed frameworks) | Observation |
|---|---:|---|
| Clear separation | 100% | Converged in 1 pass |
| Small margin (raw) | 100% | Converged in 8 passes; standardized in 1 |
| XOR (fixed order) | 50% | No convergence; constant negative prediction |
| XOR with product feature | 100% | Separable after feature transformation |
| Noisy/overlapping (raw) | 46.67% | No convergence in 30 passes |
| Unequal feature scales (raw) | 100% | Converged in 2 passes |
| Imbalanced (standardized) | 93.33% | Positive recall only 33.33% |
| Multiclass compact | 100% | One-vs-rest winner-takes-all |
| Multiclass overlapping | 79.41% | Overlap reduced performance |

The XOR results use training accuracy on all four observations; all other rows report held-out accuracy. Accuracy alone can be misleading: an always-negative classifier reaches 90% on the imbalanced test set but has zero positive recall and F1. More epochs do not guarantee convergence on overlapping data. A single linear unit cannot solve XOR; a product feature or nonlinear hidden units can overcome the limitation.

## Framework comparison
The initial Scikit-learn and PyTorch runs produced equal baseline weights (approximately [0.31891, -0.04372]), bias 0 and identical held-out predictions. Controlled sample order and initialization support reproducibility. Even under matching settings, floating-point arithmetic and internal update/tie behavior can differ. Equal predictions do not require equal weights.

## Responsible use of AI
ChatGPT provided substantial assistance with implementation, experiment design, debugging, notebook generation and draft explanations. The initial Scikit-learn and PyTorch outputs were executed and checked in the assistant's environment. TensorFlow execution and personal review are still required. Before submission, I must independently rerun all cells, inspect the results, verify the classical update rule in each implementation and be prepared to explain the code and reasoning. This disclosure should be updated to describe the validation I actually perform.
