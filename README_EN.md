# AI Mini-projects — EEG/BCI + Time-series (portfolio)

This repository contains small R&D-oriented AI prototypes.

## 1) EEG / BCI (EEGBCI, MNE)
Goal: classify motor imagery trials (T1 vs T2) from EEG signals.

**Pipeline:**
- Load EDF via MNE, band-pass 8–30 Hz
- Segment into 4s trials (epochs)
- Classical ML baselines: frequency features (alpha/beta bandpower) + SVM / Logistic Regression
- Deep Learning baseline: PyTorch 1D CNN (learning curves)

**Results (small dataset: 30 trials):**
- SVM (5-fold CV): ~0.77 ± 0.25
- PyTorch 1D CNN (5 runs): ~0.78 ± 0.16

**Outputs:** see `notebooks_output/` (model, figures, confusion matrix, learning curves).

## 2) Time-series — anomaly and change detection
Goal: detect anomalies and change points with plots and saved artifacts.

## 3) Spatiotemporal index demo (toy)
Goal: build a multi-source index, inter-annual comparison, anomaly detection,
and a structured explanation (no LLM dependency).

## How to run
1) Create a Python environment (Anaconda recommended)
2) Install: numpy, pandas, matplotlib, scipy, scikit-learn, mne, torch
3) Open the main notebook and run top-to-bottom.

## Outputs folder
`notebooks_output/` contains saved figures (PNG), summaries (TXT/JSON) and models (PTH).