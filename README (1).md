# Performance Metrics for Classification 

This mini-project contains a Jupyter notebook that teaches **classification performance metrics** using **real data (MNIST)**.

## What you’ll learn
- Confusion Matrix (TP, TN, FP, FN)
- Accuracy (and why it can be misleading for imbalanced data)
- Precision / Recall
- F1 Score
- Precision–Recall curve + choosing a decision threshold
- ROC curve + AUC
- Model comparison (SGD vs Random Forest)

## Files
- `Performance_Metrics_Classification_RealData_StepByStep.ipynb` — main notebook
- `requirements.txt` — pinned Python packages

## Setup (Windows / macOS / Linux)

### 1) Create and activate a virtual environment
**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux (bash/zsh)**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2) Install dependencies
```bash
pip install -r requirements.txt
```

### 3) Open the notebook
**VS Code**
1. Open the folder in VS Code
2. Install the “Python” and “Jupyter” extensions (if not installed)
3. Open the `.ipynb` file
4. Select the kernel from `.venv`

Or run Jupyter directly:
```bash
jupyter notebook
```

## Notes
- The notebook downloads MNIST from **OpenML** using `sklearn.datasets.fetch_openml`.
  You need an internet connection the first time you run it.
- If downloading MNIST is slow or blocked, try rerunning the cell later or from another network.


