# Machine Learning Project - Clustering and Classification 
Two Python Notebooks that integrates **unsupervised learning (clustering) and supervised learning (classification)** to predict banking transactions. This project is initiated as the final project of the **Belajar Machine Learning untuk Pemula** course at Dicoding

---

## 🔍 Overview
This project is split into two Python Notebook (.ipynb) files, and aims to group banking transaction data into meaningful categories (e.g., normal vs. suspicious transactions) using clustering, and then to use the resulting cluster assignments as targets for a classification model. The dataset used in this project is a modification of the [“Bank Transaction Dataset for Fraud Detection”](https://www.kaggle.com/datasets/thuandao/bank-transactions-dataset-for-fraud-detection) as per Dicoding's criteria

## 📖 Workflow
### 1. Unsupervised Learning (Clustering)
- Analyze the unlabeled dataset using clustering algorithms (e.g., K‑Means, DBSCAN, Hierarchical Clustering).
- Determine the optimal number of clusters using the Elbow Method, Silhouette Score, or Davies‑Bouldin Index.
- Assign cluster labels to each data point.


### 2. Supervised Learning (Classification)
- Merge the cluster labels with the original dataset.
- Build a classification model (e.g., Random Forest, XGBoost, Logistic Regression) to predict the cluster labels based on transaction features.
- Evaluate model performance using accuracy, precision, recall, F1‑score, and confusion matrix.

---

## 📁 Project Structure

```
submission-belajar-ml-untuk-pemula/
│
├── Classification/                                 # Classification Notebook and Models
│   ├── [Klasifikasi]_Submission_Akhir_BMLP.ipynb   # Main Notebook
│   ├── decision_tree_model.h5                      # Decision Tree Model
│   ├── explore_Random_Forest_classification.h5     # Random Forest Model
│   └── tuning_classification.h5                    # Hyperparameter Tuned Model
│
├── Clustering/                                     # Clustering Notebook, Models and Data
│   ├── [Clustering]_Submission_Akhir_BMLP.ipynb    # Main Notebook
│   ├── model_clustering.h5                         # Main Model
│   ├── PCA_model_clustering.h5                     # Variant Model with PCA
│   ├── data_clustering.csv                         # Data obtained from clustering
│   └── data_clustering_inverse.csv                 # Data processed inverse
|
├── Dataset/                                        # Dataset used in project
│   ├── bank_transactions_data_edited.csv
│   └── bank_transactions_data_edited.xlsx
|
└── README.md                      # This file
```

---

## 📧 Contact & Support

- 📌 Found an issue? Create an [Issue](https://github.com/YOUR_USERNAME/submission-pemda/issues)
- 💡 Have a suggestion? Start a [Discussion](https://github.com/YOUR_USERNAME/submission-pemda/discussions)
- ⭐ Found it useful? Give it a star!

---

## 🙏 Acknowledgments

- [Fashion Studio API](https://fashion-studio.dicoding.dev) for the data source
- [Dicoding Academy](https://www.dicoding.com/) for the project requirements and learning opportunity
- [Kaggle](https://www.kaggle.com/) for the initial dataset 
- Python community for excellent libraries

---

Last Updated: April 2026 | Version: 1.0.0
