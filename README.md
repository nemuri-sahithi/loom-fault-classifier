
# Loom Fault Classifier from Vibration Data

## 1. Project Overview

This project uses machine learning to classify loom conditions
from vibration sensor recordings. Four conditions are identified:
Normal, Bearing Wear, Belt Slip, and Misalignment.

The dataset contains synthetic vibration recordings from a
fictional factory.

## 2. Data Cleaning

- Original CSV records: 224
- Usable labelled recordings: 201
- Uninspected recordings: 6
- Removed missing, duplicate, disconnected, and saturated recordings.
- Standardized technician labels into four fault categories.
- Raw WAV recordings were not modified.

## 3. Feature Extraction

Extracted 12 vibration features:

- RMS, peak, crest factor, and kurtosis.
- Running speed and dominant frequency.
- Spectral centroid and spectral bandwidth.
- Energy shares across four frequency bands.

The feature dataset contains 201 rows and 17 columns.

## 4. Machine Learning Model

Algorithm: Random Forest Classifier

Parameters:
- 300 decision trees
- Random state: 42
- Balanced class weights

A majority-class Dummy Classifier was used as the baseline.

## 5. Evaluation Results

| Evaluation | Baseline Macro-F1 (Mean ± Std) | Random Forest Macro-F1 (Mean ± Std) |
|---|---:|---:|
| Scheme A: Stratified 5-Fold | 0.191 ± 0.002 | 0.964 ± 0.023 |
| Scheme B: Group 4-Fold | 0.222 ± 0.037 | 0.910 ± 0.058 |

Scheme A randomly splits recordings while preserving class
proportions. Scheme B keeps recordings from the same loom
together, evaluating generalization to unseen looms.

Scheme B gives the more realistic estimate for an engineer
deploying the model on a loom not represented in training.
Its lower score indicates some variation across loom groups.
## 6. Required 80/20 Train-Test Experiment

Features used: RMS, Peak, Crest Factor.

- Training data: 80%
- Testing data: 20%
- Random Forest accuracy: 75.61%

Confusion Matrix:

| Actual | Normal | Bearing Wear | Belt Slip | Misalignment |
|---|---:|---:|---:|---:|
| Normal | 23 | 1 | 1 | 0 |
| Bearing Wear | 6 | 0 | 0 | 0 |
| Belt Slip | 2 | 0 | 2 | 0 |
| Misalignment | 0 | 0 | 0 | 6 |

The model mainly confused bearing wear with normal.

## 7. Important Features

The three most important features were:

1. Running speed: 19.35%
2. Dominant frequency: 18.17%
3. Energy from 500–1000 Hz: 17.00%

Running speed helps identify belt slip, dominant frequency
helps detect harmonic patterns associated with misalignment,
and high-frequency energy can help identify bearing wear.

## 8. Error Review

Thirteen misclassified recordings and two low-confidence
correct predictions were inspected.

Main observations:
- Some belt-slip recordings had frequencies close to 10 Hz.
- Some misalignment recordings showed a 20.5 Hz component
  but were predicted as normal.
- High-frequency energy overlapped between normal and
  bearing-wear recordings.

More representative recordings and improved transient and
harmonic features may improve classification.

## 9. Uninspected Predictions

The final model was trained on all 201 labelled recordings
and generated predictions for six uninspected recordings.

Results are saved in uninspected_predictions.csv.

## 10. Limitation

The dataset is synthetic and relatively small. These results
cannot establish real-world industrial fault detection
performance or machine safety.

## 11. What i learned

The Random Forest model achieved an accuracy of 75.61% on the 20% test dataset. It correctly classified most normal and misalignment recordings. However, it failed to identify all six bearing-wear recordings, predicting them as normal. It also confused some belt-slip recordings with normal recordings. This shows that RMS, peak, and crest factor alone are not sufficient to distinguish every fault condition. I would not trust this model for real factory use because missing a fault could affect machine safety. More real-world vibration data and additional frequency-domain features are needed to improve its reliability.

## 12. Project Files

- features.csv
- cleaning_log.md
- error_review.md
- uninspected_predictions.csv
- README.md
- Loom fault classifier notebook

