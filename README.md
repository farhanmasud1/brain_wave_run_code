## Overview
This repository contains the complete implementation of the research paper:
**"Emotion detection using AI with explainable AI based perception: A comparative analysis between machine learning and deep learning."**

The project presents a comprehensive comparison between traditional Machine Learning (ML) and Deep Learning (DL) approaches for EEG-based emotion recognition. Additionally, Explainable Artificial Intelligence (XAI) techniques are employed to improve model interpretability and analyze feature importance.
The implementation includes data preprocessing, model training, evaluation, visualization, and explainability analysis.
---

# Research Highlights
* Comparative study of Machine Learning and Deep Learning models
* EEG-based binary emotion classification
* Explainable AI using LIME and SHAP
* Partial Dependence Plot (PDP)
* XAI Consistency Analysis
* Comprehensive visualization and performance evaluation
---
# Datasets
Two publicly available EEG datasets were used.
1. Emotion Bandpower Dataset
2. Gamma-Theta Enhanced EEG Dataset

The datasets contain EEG statistical and spectral features for binary emotion recognition tasks such as:
* Relaxed vs Not Relaxed
* Funny/Happy vs Not Funny/Happy
  Dataset link- https://www.kaggle.com/datasets/miwash/emotions-dataset/data
---
# Machine Learning Models
The repository includes the implementation of:
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbor (KNN)
* XGBoost
---
# Deep Learning Models
Implemented Deep Learning architectures include:
* MobileNetV2
* ResNet50
* VGG16
* LSTM
* EEG-Former
* Swin Transformer
---
# Explainable AI
To improve transparency and model interpretability, the following XAI methods are implemented:
* LIME
* SHAP
* Partial Dependence Plot (PDP)

In addition, explanation consistency is evaluated using:
* Spearman Rank Correlation
* Feature Overlap Score
* Agreement on Feature Significance
---
# Performance Evaluation
The models are evaluated using:
* Accuracy
* Precision
* Recall
* F1-score
* ROC Curve
* Precision-Recall Curve
* Confusion Matrix
* Learning Curve
---
# Data Preprocessing
The preprocessing pipeline includes:
* Missing value inspection
* Duplicate removal
* Feature normalization
* Label encoding
* Min-Max Scaling
* Pseudo-image generation for CNN-based models
---
# Requirements
Python 3.10+
Main libraries:
* TensorFlow
* Keras
* Scikit-learn
* XGBoost
* NumPy
* Pandas
* Matplotlib
* Seaborn
* SHAP
* LIME
* OpenCV
---
# How to Run
1. Download the datasets.
2. Place the datasets inside the Dataset folder.
3. Install all required libraries.
4. Run the preprocessing script.
5. Train any Machine Learning or Deep Learning model.
6. Evaluate the trained model.
7. Run Explainable AI scripts for interpretation.
---
# Research Contribution
This implementation provides:
* End-to-end EEG emotion recognition pipeline
* Comparison between multiple ML and DL models
* Explainable AI framework
* Model interpretation using LIME, SHAP, and PDP
* XAI consistency validation
---
# Citation
If you use this repository in your research, please cite the corresponding published paper.
---
# Author

Farhan Masud Nayem

Department of Computer Science and Engineering

Netrokona University, Bangladesh

---

# License

This repository is intended for academic and research purposes.
