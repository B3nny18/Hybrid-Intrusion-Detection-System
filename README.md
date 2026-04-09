# Hybrid Intrusion Detection System

A two-stage network intrusion detection pipeline combining K-Means clustering with a PyTorch deep neural network, trained and evaluated on the NSL-KDD dataset.

## Overview

This project implements a hybrid IDS that uses K-Means clustering to identify anomalous traffic patterns, then applies a PyTorch DNN for multi-class attack classification across the following categories:

- DoS (Denial of Service)
- Probe
- R2L (Remote to Local)
- U2R (User to Root)
- Normal traffic

## Dataset

Uses the [NSL-KDD dataset](https://www.kaggle.com/datasets/hassan06/nslkdd). Download `KDDTrain+.txt` and `KDDTest+.txt` from that link and place them in the project root before running the notebook.

## Usage

1. Clone the repo and install dependencies:

```bash
git clone https://github.com/B3nny18/hybrid-ids-nsl-kdd.git
cd hybrid-ids-nsl-kdd
pip install torch scikit-learn pandas numpy matplotlib seaborn
```

2. Open and run `Clustering&Classification.ipynb` in Jupyter top to bottom.

## Results

| Metric    | Score |
|-----------|-------|
| Precision |       |
| Recall    |       |
| F1-Score  |       |

**Visualizations generated:**

![Elbow Curve](elbow_curve.png)
![Cluster Heatmap](cluster_heatmap.png)
![Training Curves](training_curves.png)
![Confusion Matrix](confusion_matrix.png)

## Background

Built for **CSE 4089 – Applications of AI for Cybersecurity** at New Mexico Institute of Mining and Technology.

## License

MIT
