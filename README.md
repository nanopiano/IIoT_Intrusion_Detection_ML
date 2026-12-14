# IIoT Intrusion Detection with Machine Learning

An end-to-end machine learning project for detecting attacks in industrial IoT network traffic using the WUSTL-IIOT-2021 dataset. The project combines data exploration and preprocessing with a comparison of a Multi-Layer Perceptron (MLP) and XGBoost.

This repository documents the work completed for CSEC 520/CSEC 620 Lab 3: Cyber Analytics and Machine Learning.

## Project Results

The final experiment compared two binary classifiers on a held-out test set:

| Model | Accuracy | Precision | Recall | F1-score | FPR | FNR | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| MLP | 1.0000 | 0.9997 | 0.9997 | 0.9997 | 0.0000 | 0.0003 | 1.0000 |
| XGBoost | 1.0000 | 0.9999 | 0.9998 | 0.9998 | 0.0000 | 0.0002 | 1.0000 |

XGBoost was selected as the preferred model because it achieved the higher validation F1-score (0.9999) and a slightly lower false-negative rate on the test set. The performance difference is small, and both models achieved near-perfect results on this particular dataset split.

## Dataset

The experiment uses the WUSTL-IIOT-2021 network traffic dataset.

- Original size: 1,194,464 records and 49 columns
- Cleaned size: 1,194,455 records and 42 columns
- Input features: 41 numeric network-flow features
- Target: 0 for normal traffic and 1 for attack traffic
- Missing values: 9 records, removed before splitting
- Class distribution:
  - Normal: 1,107,441 records (92.7151%)
  - Attack: 87,014 records (7.2849%)
- Traffic types include normal traffic, DoS, reconnaissance, command injection, and backdoor traffic

Following the dataset guidance, `StartTime`, `LastTime`, `SrcAddr`, `DstAddr`, `sIpId`, and `dIpId` were removed because they contain identifiers or timestamps that may generalize poorly.

The dataset is not stored in this repository. Download `WUSTL-IIOT-2021.csv` and place it in a ZIP archive for use with the notebooks.

## Workflow

1. Explore data types, feature ranges, missing values, class balance, and feature correlations.
2. Remove non-generalizable fields and incomplete records.
3. Keep `Target` as the binary label and remove `Traffic` from model inputs.
4. Split the cleaned data with a stratified 70%/15%/15% train, validation, and test split.
5. Undersample only the training set to a 1:3 attack-to-normal ratio.
6. Standardize features for MLP training using a scaler fitted on the sampled training data only.
7. Train and compare five MLP configurations on the validation set.
8. Train XGBoost with the original, unscaled feature values.
9. Select one F1-maximizing decision threshold for each model on validation data.
10. Evaluate both models once on the untouched test set and compare ROC-AUC, false-positive rate, and false-negative rate.

## MLP Configuration

The MLP configuration was selected by a manual hyperparameter comparison, not by a
hyperparameter-optimization library. The notebook trained five predefined MLP
configurations and selected the configuration that achieved the highest validation
F1-score; each configuration's decision threshold was also selected by maximizing
F1 on the validation set. The test set remained untouched. The selected
configuration was:

- Hidden layers: `(128, 128)`
- Activation: `tanh`
- Optimizer: Adam
- Alpha: `0.001`
- Initial learning rate: `0.0005`
- Batch size: `512`
- Maximum iterations: `100`

The validation F1-score was `0.9998`, and the selected decision threshold was `0.5391`.

## XGBoost Configuration

The XGBoost experiment used:

- 200 estimators
- Maximum depth of 6
- Learning rate of 0.1
- 80% row subsampling
- 80% feature subsampling
- Hist-based training
- Binary logistic objective
- `scale_pos_weight=1`
- Random state of 42

The validation F1-score was `0.9999`, and the selected decision threshold was `0.9193`.

## Notebooks

Run the notebooks in the following order:

| Notebook | Purpose | Includes |
|---|---|---|
| [`01_wustl_iiot_exploratory_analysis.ipynb`](notebooks/01_wustl_iiot_exploratory_analysis.ipynb) | **Exploration only** | Dataset structure, feature statistics, missing values, class balance, correlations, and exploratory visualizations. |
| [`02_mlp_vs_xgboost_intrusion_detection.ipynb`](notebooks/02_mlp_vs_xgboost_intrusion_detection.ipynb) | **Exploration and machine learning** | Exploratory data analysis plus preprocessing, sampling, MLP and XGBoost training, threshold selection, testing, and model comparison. |

## Requirements

- Python 3
- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
- XGBoost
- SciPy
- joblib

Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Running the Project

The notebooks were designed for Google Colab.

For the exploratory notebook, place the dataset ZIP in Google Drive and update the ZIP path and label column names in the data-loading cell.

For the model comparison notebook, place the dataset ZIP in Google Drive as `Lab3/dataset.zip`, mount Google Drive, and run the cells in order. The notebook expects the ZIP archive to contain exactly one CSV file.

The project can also be run locally after updating the data-loading paths and providing the required CSV inside the ZIP archive.

## Repository Layout

```text
IIoT_Intrusion_Detection_ML/
├── notebooks/
│   ├── 01_wustl_iiot_exploratory_analysis.ipynb
│   └── 02_mlp_vs_xgboost_intrusion_detection.ipynb
├── requirements.txt
└── README.md
```

## Limitations

The reported scores are based on one random 70%/15%/15% split of WUSTL-IIOT-2021. Strong feature correlations, class imbalance, and potential dataset-specific patterns should be considered when interpreting the results. Cross-dataset or cross-time validation is needed before treating the models as suitable for a separate industrial network environment.

## Author

Nadeen Ahmad
