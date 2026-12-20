<div align="center">

# FraudScope: IEEE-CIS Fraud Detection Research

### A project exploring practical engineering and software solutions.

> A leakage-aware research workflow for transaction-fraud detection using the IEEE-CIS dataset.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57)](https://lightgbm.readthedocs.io/) [![pytest](https://img.shields.io/badge/Tests-pytest-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)

[Dataset](https://www.kaggle.com/competitions/ieee-fraud-detection/data) • [Source](src/) • [Tests](tests/) • [Documentation](docs/)

</div>
udScope: IEEE-CIS Fraud Detection Research

> A leakage-aware research workflow for transaction-fraud detection using the IEEE-CIS dataset.

This repository is intended to hold a reproducible, Colab-friendly fraud-detection workflow. Its existing project documentation describes dataset auditing, chronological validation, feature engineering, a LightGBM baseline, and optional anomaly-scoring experiments.

## Dataset

The real IEEE-CIS competition data is not included. Access it through the [Kaggle competition dataset](https://www.kaggle.com/competitions/ieee-fraud-detection/data).

Required files:

- `train_transaction.csv`
- `train_identity.csv`

The tables are joined using `TransactionID`; the target is `isFraud`. Any synthetic sample is for pipeline smoke tests only and must not be used for model-performance claims.

## Planned workflow

1. Audit dataset schema and missingness.
2. Join transaction and identity tables.
3. Create chronological train/validation/test partitions using `TransactionDT`.
4. Fit preprocessing on training data only.
5. Train a LightGBM baseline.
6. Evaluate Average Precision, precision, recall, F1, and recall at a fixed alert budget.
7. Run feature-engineering ablations.
8. Explore anomaly scores as a separate signal.

## Requirements

The dependency manifest specifies Python 3.10+ and the following principal libraries:

- pandas
- NumPy
- scikit-learn
- LightGBM
- Matplotlib
- pytest

Install the dependencies with:

```bash
git clone https://github.com/blank-josh/fraud_detection_model.git
cd fraud_detection_model
python -m venv .venv

# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python -m pip install -e .
```

## Repository status

**The current tracked branch contains the project metadata, dependency manifest, and README, but does not contain the source package, notebooks, tests, or data files described in the original project plan.** The local/Colab workflow is not runnable from this repository snapshot alone. Add the implementation and guided notebook before treating this as a ready-to-run project.

## Methodology safeguards

- Never use `isFraud` as a model feature.
- Exclude `TransactionID` from model inputs by default.
- Use `TransactionDT` for ordering; it is an elapsed-time offset, not a wall-clock timestamp.
- Fit imputers, encoders, and scalers on training data only.
- Do not tune thresholds on the final test set.
- Do not interpret shared identifiers as proof of fraud rings.
- Keep synthetic smoke-test results separate from real-data results.

## License

See `LICENSE` for the applicable terms.
