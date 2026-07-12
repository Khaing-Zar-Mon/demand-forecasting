# Dataset — Store Item Demand Forecasting

This document describes the dataset used in this project and provides instructions on how to obtain it.

---

## Source

The dataset is provided by the **Kaggle competition**:

> **Store Item Demand Forecasting Challenge**
> Predict 3 months of item-level sales data at different store locations.

📥 **Download the dataset here:**
[https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

> **Note:** A free Kaggle account is required to download the data. You must also accept the competition rules before gaining access to the files.

---

## Dataset Files

| File | Description |
|------|-------------|
| `train.csv` | Historical daily sales data used for model training |
| `test.csv` | Target date ranges for which sales must be predicted |
| `sample_submission.csv` | A sample submission file in the correct format |

---

## Data Schema

### `train.csv`

| Column | Type | Description |
|--------|------|-------------|
| `date` | string | Date of the sales record (`YYYY-MM-DD`) |
| `store` | integer | Store ID (1–10) |
| `item` | integer | Item ID (1–50) |
| `sales` | integer | Number of units sold on that day |

### `test.csv`

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Unique row identifier |
| `date` | string | Date of the forecast period (`YYYY-MM-DD`) |
| `store` | integer | Store ID (1–10) |
| `item` | integer | Item ID (1–50) |

---

## Dataset Statistics

- **Training period:** January 1, 2013 – December 31, 2017 (5 years)
- **Forecast horizon:** January 1, 2018 – March 31, 2018 (3 months)
- **Stores:** 10
- **Items per store:** 50
- **Total training records:** ~913,000 rows

---

## Setup Instructions

After downloading, place the dataset files in the **root directory** of this repository:

```
demand-forecasting/
├── train.csv            ← place here
├── test.csv             ← place here
├── sample_submission.csv
├── item-level-sales-forecasting.ipynb
├── requirements.txt
└── DATASET.md
```

> ⚠️ The CSV files are excluded from version control via `.gitignore` to keep the repository lightweight. You must download them separately from Kaggle.

---

## Kaggle API Download (Optional)

If you have the [Kaggle API](https://github.com/Kaggle/kaggle-api) installed and configured, you can download the dataset directly from the command line:

```bash
kaggle competitions download -c demand-forecasting-kernels-only
unzip demand-forecasting-kernels-only.zip
```

---

## License

This dataset is provided under the terms of the Kaggle competition. Please refer to the [competition page](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data) for the full terms and conditions of use.
