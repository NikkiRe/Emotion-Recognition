# Emotion Recognition

Classification of emotional states from facial images using deep learning.

## Overview

This project implements emotion recognition from images using two main approaches:

1. **Custom CNN** - Convolutional Neural Network with hyperparameter optimization
2. **Transfer Learning** - VGG16 with baseline and fine-tuning configurations

## Dataset

- **Classes:** Angry, Happy, Sad
- **Images:** ~200+ per class
- **Split:** Train (72%), Validation (18%), Test (10%)

## Results

| Model | Test Accuracy |
|--------|---------------|
| VGG16 Fine-tuning | **97.79%** |
| VGG16 Baseline | ~96-97% |
| Best CNN | ~94-96% |

## Requirements

- Python 3.9+
- TensorFlow 2.15+
- scikit-learn, pandas, numpy, matplotlib, seaborn

## Installation

```bash
pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
```

## Usage

Run the Jupyter notebook:

```bash
jupyter notebook emotion_recognition_lab_clean.ipynb
```

## Files

- `emotion_recognition_lab_clean.ipynb` - Main notebook with all experiments
- `lab_report.tex` - LaTeX report for academic submission
- `cnn_results.csv` - Results of all CNN experiments
- `lab_report.md` - Generated markdown report

## Authors

- Lab work for Neural Technologies course
- Moscow State Technical University (Bauman)

## License

Educational purposes only.
