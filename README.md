\# Applied ML Projects — Portfolio



A small collection of \*\*R\&D-style machine learning prototypes\*\* built in Python, with a focus on \*\*reproducible experiments\*\*, \*\*clear evaluation\*\*, and \*\*saved results\*\* (figures / reports).



\## What’s inside



\### 1) EEG / BCI — Motor imagery classification (EEGBCI)

End-to-end EEG pipeline:

\- Data loading and preprocessing with \*\*MNE\*\* (band-pass 8–30 Hz, trial segmentation)

\- \*\*Classical ML baselines\*\* (frequency-based features + SVM / Logistic Regression)

\- \*\*Deep Learning baseline\*\*: PyTorch \*\*1D CNN\*\* with learning-curve tracking

\- Evaluation includes \*\*cross-validation / repeated runs\*\* (small dataset → variance expected)



\### 2) Time-series analysis

\- \*\*Anomaly detection\*\* (IsolationForest)

\- \*\*Change-point detection\*\* (z-score on differences)

\- Results saved as plots + short summaries



\### 3) Spatiotemporal index demo (toy)

A multi-source index demo inspired by real spatiotemporal workflows:

\- Inter-annual comparison, anomaly detection

\- Structured explanation from multiple factors (no LLM dependency)



\## Results \& artifacts

Saved outputs are available in `notebooks\_output/`, including:

\- Model weights (e.g., `eegnet\_tiny.pth`)

\- Learning curves (`training\_loss.png`, `accuracy\_over\_epochs.png`)

\- Confusion matrix and additional figures

\- JSON/TXT summaries for quick review



\## How to run

1\. Create a Python environment (Anaconda recommended)

2\. Install dependencies: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`, `mne`, `torch`

3\. Open and run the main notebook(s)



\## Notes

These projects use \*\*small public datasets\*\* for fast prototyping. Reported metrics are provided with

appropriate evaluation (CV / repeated splits) to avoid over-interpretation.

