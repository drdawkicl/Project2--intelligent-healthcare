# Intelligent Healthcare Analytics
DASC-5380 — Clarence D. Dawkins

Predict recorded early readmission (<30 days) and investigate simulated resource allocation. Educational research, not a clinical tool.

## Analysis sequence

1. [Prepare hospital encounters and examine readmission patterns](Healthcare_Step1.ipynb)
2. [Fit an SVM and analyze clusters and transition probabilities](Healthcare_Step2.ipynb)
3. [Compare simulated resource allocation strategies](Healthcare_Step3.ipynb)
4. [Tune and evaluate predictive models](Healthcare_Step4.ipynb)
5. [Compare neural models with earlier classifiers](Healthcare_Step5.ipynb)

## Run locally

From the repository root, use Python 3.11 and an internet connection for package installation and the initial data download.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py --check
python run.py
```

On Windows PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`. The check compiles each Python cell without downloading data or training models. The full run executes notebooks in order and leaves the source files unchanged. For interactive work, launch `jupyter notebook` and run each notebook from top to bottom in sequence.

The pinned versions define a proposed environment for replication. Historical results may vary with hardware, library versions and training randomness. Generated files stay local in `data/` and `results/`. Clear notebook outputs before committing changes.

Keep encounter records, identifiers, individual predictions and adjacency matrices private. Compare the generated `deep_metrics.csv` and `predictive_metrics.csv` with the aggregate model comparison in `verified_aggregate_results/`.

## Results
The reference CSV and charts summarize the December 7, 2026 run. Values are rounded. Re-execution may vary by software version and hardware. Transformer test AP 0.2028, ROC-AUC 0.6424; gradient boosting led validation AP. Integer programming assigned 40 appointments for $5,991 under simulated assumptions.

Dataset: https://archive.ics.uci.edu/dataset/296/diabetes-130-us-hospitals-for-years-1999-2008

## Limitations
Historical data, patient-disjoint but non-temporal split, conceptual Markov transitions, simulated intervention effects and costs, modest discrimination, limited tuning, no external validation.
