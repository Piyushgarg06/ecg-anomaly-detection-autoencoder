# ECG Anomaly Detection using Autoencoders

This repository implements an **unsupervised anomaly detection system** for ECG signals using a **neural network autoencoder**.  
The model is trained exclusively on **normal ECG signals** and detects anomalies based on **reconstruction error**, rather than explicit classification.

---

## Overview

Instead of predicting labels, the autoencoder learns a compact representation of **normal ECG patterns** and attempts to reconstruct them.  
ECG signals that deviate significantly from learned normal structure result in **high reconstruction error** and are flagged as anomalies.

This approach is suitable for scenarios where:
- Abnormal events are rare
- Labels are incomplete or noisy
- Over-flagging normal data is undesirable

---

## Dataset

- ECG signals derived from the **MIT-BIH Arrhythmia dataset**
- Each ECG sample contains **188 numerical values**
- All values are **pre-normalized to the range [0, 1]**
- Data is split into:
  - Normal ECG signals
  - Abnormal ECG signals

No additional feature scaling or encoding is required.

---

## Methodology

### Model Architecture

A fully connected autoencoder is used with gradual compression:
188 → 128 → 64 → 32 → 16 → 32 → 64 → 128 → 188

- Bottleneck size: **16**
- Hidden layer activation: **ReLU**
- Output activation: **Sigmoid** (ensures output remains in [0, 1])

---

### Training Strategy

- The model is trained **only on normal ECG signals**
- Normal data is split into training and validation sets
- Training objective: minimize **Mean Squared Error (MSE)** between input and reconstructed signal
- Optimizer: **Adam**
- Learning rate: **0.001**
- Epochs: **25**

---

## Reconstruction Error

For each ECG sample:

- Let **x** be the original ECG signal
- Let **x̂** be the reconstructed signal

Reconstruction error is defined as:
error = mean((x - x̂)²)

This produces **one scalar anomaly score per sample**, representing how well the model can reconstruct that ECG signal.

---

## Threshold-Based Anomaly Detection

A conservative anomaly threshold is defined using **only normal ECG statistics**:
threshold = mean(normal_error) + 3 × std(normal_error)


ECG samples with reconstruction error above this threshold are flagged as anomalies.

This design:
- Minimizes false alarms
- Preserves normal ECG signals
- Flags only strong deviations unlikely to be normal

---

## Evaluation Philosophy

This project does **not** perform traditional binary classification.

- The model outputs **anomaly scores**, not class labels
- Metrics such as accuracy, precision, recall, or confusion matrices are not intrinsic
- Evaluation focuses on:
  - Reconstruction error distributions
  - Statistical separation between normal and abnormal signals
  - False alarm rate on normal ECGs

Threshold-based classification metrics may be computed only as **secondary reference**.
---

## Reproducibility

- Trained model weights are saved after training
- Evaluation is performed using saved weights
- This prevents accidental retraining and ensures reproducible results

---

## Project Structure
├── data/ # ECG data (not included if large)
├── notebooks/ # Training and evaluation notebooks
├── models/ # Saved model weights
├── README.md
├── .gitignore

---

## Future Work

- Experiment with different bottleneck sizes
- Explore convolutional autoencoders for temporal feature learning
- Improve thresholding strategies
- Extend to multi-lead ECG signals

---

## Conclusion

This project demonstrates that autoencoders can effectively model normal ECG structure and detect anomalies using reconstruction error.  
The approach is unsupervised, interpretable, and aligned with real-world anomaly detection requirements.


