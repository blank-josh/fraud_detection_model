<div align="center">

# FraudScope

### A leakage-aware machine learning workflow for credit card fraud detection.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-Modeling-2E8B57)](https://lightgbm.readthedocs.io/)
[![pytest](https://img.shields.io/badge/Tests-pytest-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)

[Dataset](https://www.kaggle.com/competitions/ieee-fraud-detection/data) • [Source Code](src/) • [Tests](tests/) • [Documentation](docs/)

</div>

---

## About FraudScope

FraudScope is a reproducible, Colab-friendly fraud-detection project built around the IEEE-CIS Fraud Detection dataset. It combines data auditing, chronological validation, supervised classification, feature engineering, and cost-aware evaluation.

A key focus is avoiding information leakage, which can make fraud-detection results look much stronger than they really are.

The repository includes a small synthetic sample for checking the pipeline structure. It is not suitable for reporting model-performance results.

## Features

- **Data auditing** — Inspect input schemas, missing values, and data quality.
- **Transaction and identity integration** — Join the competition tables using `TransactionID`.
- **Chronological validation** — Split data using `TransactionDT` to preserve temporal ordering.
- **Leakage-aware preprocessing** — Fit imputers, encoders, and scalers on training data only.
- **LightGBM baseline** — Train a gradient-boosted fraud classifier.
- **Feature engineering** — Evaluate additional transaction and identity-derived features.
- **Cost-aware evaluation** — Report average precision, precision, recall, F1, and recall at a fixed alert budget.
- **Automated checks** — Use tests to validate core pipeline behaviour.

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

The real IEEE-CIS competition data is not included in this repository. It must be downloaded separately and used in accordance with Kaggle's competition terms.

Required files:

- `train_transaction.csv`
- `train_identity.csv`

Place them under:

```text
data/
└── raw/
    └── ieee_cis/
        ├── train_transaction.csv
        └── train_identity.csv
```

## Getting Started

### Requirements

- Python 3.10+
- pip
- Kaggle account and access to the competition dataset for the full experiment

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

The guided entry point is `notebooks/FraudScope_M1.ipynb`. Upload the project or notebook to Colab and follow the data setup instructions.

Keep the synthetic sample enabled for a quick pipeline smoke test. Disable it only after placing the real competition files in the configured data directory.

## Design Principles

- Never fit preprocessing steps on validation or test data.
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

Real-data results require the separately downloaded IEEE-CIS files. Synthetic sample data is only for verifying that the project runs. Offline metrics do not establish production readiness, and thresholds should be selected for the intended operational context.

## Contributing

Issues and pull requests are welcome. Include the motivation, methodology, and relevant test results with substantial changes.

## License

See [LICENSE](LICENSE) for licensing terms.
