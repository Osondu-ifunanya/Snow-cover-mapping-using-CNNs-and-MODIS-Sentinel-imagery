

# ❄ Snow Cover Mapping using CNN and MODIS/Sentinel Imagery (Synthetic Data)

## 📌 Overview

This project demonstrates **snow cover mapping** using a **Convolutional Neural Network (CNN)** trained on **synthetic MODIS and Sentinel imagery**. The goal is to classify snow-covered and non-snow-covered regions for monitoring seasonal and climate change patterns.

## 🛰 Data

* **Synthetic MODIS imagery** – Simulated medium-resolution imagery for snow detection.
* **Synthetic Sentinel-2 imagery** – Higher resolution simulated data for improved classification accuracy.
* **Labels** – Binary classes: *Snow* (1) and *No Snow* (0).

## 🧠 Model

* **CNN architecture** for pixel-level classification.
* Input: Stacked MODIS + Sentinel synthetic data bands.
* Output: Snow/No Snow classification mask.

## ⚙ Workflow

1. Generate synthetic MODIS and Sentinel-2 data.
2. Preprocess: Normalize, crop patches, and prepare labels.
3. Train CNN model on synthetic dataset.
4. Evaluate accuracy, precision, recall, and F1-score.
5. Predict snow cover maps for test imagery.

## 📊 Outputs

* Trained CNN model weights.
* Snow cover classification maps.
* Evaluation metrics.

## 🚀 Requirements

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow rasterio
```

## 📌 Use Cases

* **Climate monitoring**
* **Seasonal snow cover tracking**
* **Water resource management**
* **Glacier studies**


