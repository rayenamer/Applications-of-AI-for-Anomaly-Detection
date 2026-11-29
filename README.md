<div align="center">

# Applications of AI for Anomaly Detection

**Detecting network intrusions in the KDD Cup 99 dataset with XGBoost, Autoencoders and GANs.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

</div>

## Features

- **Supervised detection** — GPU-accelerated XGBoost classifies each connection by attack type.
- **Unsupervised detection** — a deep Autoencoder flags anomalies by reconstruction error (MSE + threshold).
- **Generative detection** — a GAN trained only on normal traffic scores how "unreal" a packet looks.
- **Shared preprocessing** — one-hot encoding, label encoding and a 75/25 split in `preprocess_data.py`.
- **Tunable imbalance** — `--pct_anomalies` controls the ratio of anomalies to normal traffic.
- **Assessment** — `Final Assessment.ipynb` combines the techniques end to end.

## How it works

```mermaid
flowchart LR
  A[kddcup.data.corrected] --> B[preprocess_data.py]
  B --> C[(preprocessed_data_full.pkl)]
  C --> D[XGBoost]
  C --> E[Autoencoder]
  C --> F[GAN]
```

| Notebook | Approach | Labels used |
|---|---|---|
| `...GPU-Accelerated XGBoost.ipynb` | Multi-class tree boosting | Yes |
| `Network Anomaly Detection using Autoencoders.ipynb` | Reconstruction error | No |
| `Anomaly Detection in Network Data using GANS.ipynb` | Discriminator score | Normal only |
| `Final Assessment.ipynb` | Combined exercise | Yes |

## Quick start

Requires Python 3, Jupyter, pandas, scikit-learn, xgboost, tensorflow and the KDD99 file at `data/kddcup.data.corrected`.

```bash
git clone https://github.com/rayenamer/Applications-of-AI-for-Anomaly-Detection.git
cd Applications-of-AI-for-Anomaly-Detection
python preprocess_data.py --pct_anomalies 0.01
jupyter notebook
```

## Project structure

```
.
├── preprocess_data.py   # builds preprocessed_data_full.pkl from KDD99
├── *.ipynb              # one lab per technique + final assessment
└── C-TC-01-*.pptx       # course slides
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `FileNotFoundError: ./data/kddcup.data.corrected` | Download KDD Cup 99 and place it in `data/` |
| Notebook can't find `preprocessed_data_full.pkl` | Run `python preprocess_data.py` first (the pickle is not versioned, ~370 MB) |
