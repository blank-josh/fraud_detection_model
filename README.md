<div align="center">

# FraudScope

### A leakage-aware workflow for credit card fraud detection research.

A reproducible, Colab-friendly project that combines data auditing, chronological validation, supervised fraud classification, feature engineering, and cost-aware evaluation.

[Dataset](https://www.kaggle.com/competitions/ieee-fraud-detection/data) · [Source](src/) · [Tests](tests/)

</div>

---

## Overview

FraudScope explores a practical fraud-detection workflow using the IEEE-CIS Fraud Detection dataset. The project is structured to make data preparation and evaluation explicit, with particular attention to class imbalance and information leakage.

The repository includes a small synthetic sample for checking the pipeline structure. It is not suitable for reporting model-performance results.

## Workflow

1. Audit the input tables, schema, and missing values.
2. Join transaction and identity data using `TransactionID`.
3. Create chronological train, validation, and test partitions using `TransactionDT`.
4. Fit preprocessing steps on training data only.
5. Train a LightGBM baseline.
6. Evaluate average precision, precision, recall, F1, and recall at a fixed alert budget.
7. Run feature-engineering ablations.
8. Explore optional anomaly scores and future extensions.

## Dataset Setup

The real IEEE-CIS competition data is **not included** in this repository. It is subject to Kaggle's competition terms and must be downloaded separately.

Required files:

- `train_transaction.csv`
- `train_identity.csv`

Download them from the [IEEE-CIS Fraud Detection competition](https://www.kaggle.com/competitions/ieee-fraud-detection/data), then place them under:

```text
data/
└── raw/
    └── ieee_cis/
        ├── train_transaction.csv
        └── train_identity.csv
```

The exact data directory can be changed in the notebook or configuration.

## Getting Started

### Requirements

- Python 3.10+
- pip
- Kaggle account and permission to access the competition data for the full experiment

### Local Setup

```bash
git clone https://github.com/blank-josh/fraud_detection_model.git
cd fraud_detection_model

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and the local package:

```bash
pip install -r requirements.txt
python -m pip install -e .
pytest -q
```

### Google Colab

The guided entry point is:

```text
notebooks/FraudScope_M1.ipynb
```

Upload the project or notebook to Colab, then follow the notebook's data setup instructions. Keep the synthetic sample enabled for a quick pipeline smoke test. Disable it only after placing the real competition files in the configured data directory.

## Design Principles

- Never fit imputers, encoders, or scalers on validation or test data.
- Never include `isFraud` as a model feature.
- Exclude `TransactionID` from model inputs by default.
- Use `TransactionDT` for chronological ordering; it is an elapsed-time offset, not a wall-clock timestamp.
- Do not treat shared identifiers as proof of coordinated fraud.
- Keep synthetic smoke-test results separate from real-data evaluation.

## Project Structure

```text
.
├── notebooks/       # Guided Colab workflow
├── src/fraudscope/  # Reusable audit and evaluation code
├── tests/           # Automated checks
├── data/sample/     # Synthetic smoke-test data
├── docs/            # Workflow and research notes
└── reports/         # Generated reports and experiment outputs
```

## Limitations

- Real-data results require the separately downloaded IEEE-CIS files.
- Synthetic sample data is only for verifying that the project runs.
- Fraud patterns and data distributions can change; offline metrics do not establish production readiness.
- Thresholds and alert budgets should be selected for the intended operational context.

## Contributing

Issues and pull requests are welcome. Please include the motivation, methodology, and any relevant test results with substantial changes.

## License

See [LICENSE](LICENSE) for licensing information.
