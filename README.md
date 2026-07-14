# Megalithic Archaeological Analysis & Preservation Modeling

A collection of Jupyter notebooks for the spatial analysis of megalithic archaeological sites and machine learning-based preservation modeling. The project focuses on identifying spatial patterns, understanding site distributions, and predicting preservation conditions using GIS, statistical analysis, and classification models.

---

## Repository Structure

```text
ARCHAEOLOGICAL PROJECT/
│
├── data/
│
├── ML/
│   ├── outputs/
│   ├── saved_models/
│   ├── megalith_preservation_improved.ipynb
│   └── megalith_preservation_model_Dantari.ipynb
│
├── outputs/
│
├── Report Output/
│
├── Vidarbha data/
│
├── better megalithic df.csv
├── Dantari Hill.ipynb
├── Vidarbha_Analysis.ipynb
├── Vidarbha_MegalithSites.csv
│
└── README.md
```

---

## Project Overview

This repository contains four primary notebooks:

### 1. Dantari Hill Analysis
**File:** `Dantari Hill(2).ipynb`

Performs spatial and statistical analysis of archaeological monuments from the Dantari Hill region.

**Key Features**
- Data cleaning and preprocessing
- GeoPandas spatial analysis
- Coordinate validation
- Spatial clustering (DBSCAN)
- Principal Component Analysis (PCA)
- Correlation analysis
- Kernel Density Estimation (KDE)
- Interactive and static visualizations

---

### 2. Vidarbha Regional Analysis
**File:** `Vidarbha_Analysis(3).ipynb`

Comprehensive GIS analysis of archaeological sites across the Vidarbha region.

**Key Features**
- Dataset preprocessing
- Geospatial data integration
- Regional distribution analysis
- Statistical summaries
- Spatial visualizations
- Comparative archaeological analysis

---

### 3. Improved Megalith Preservation Model
**File:** `megalith_preservation_improved(1).ipynb`

An enhanced machine learning workflow for predicting monument preservation status.

**Features**
- Feature engineering
- Distance-based spatial features
- Local monument density calculation
- Cluster-level feature aggregation
- SMOTE oversampling
- Gradient Boosting
- Random Forest comparison
- Model evaluation

---

### 4. Dantari Preservation Prediction Model
**File:** `megalith_preservation_model_Dantari.ipynb`

Machine learning pipeline for predicting preservation conditions of megalithic monuments.

**Features**
- Data preprocessing
- Target label cleaning
- Class merging
- Feature engineering
- Train-test split
- Hyperparameter tuning
- Model evaluation
- Performance metrics

---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- GeoPandas
- Shapely
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- SciPy
- Statsmodels
- Folium

---

# Analysis Performed

- Data Cleaning
- Geospatial Processing
- Coordinate Validation
- Exploratory Data Analysis
- Correlation Analysis
- Principal Component Analysis (PCA)
- Spatial Clustering (DBSCAN)
- Kernel Density Estimation (KDE)
- Feature Engineering
- Machine Learning Classification
- Model Comparison
- Performance Evaluation

---

# Machine Learning Models

The repository includes implementations of:

- Random Forest Classifier
- Gradient Boosting Classifier

Evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Feature Importance

---

# Requirements

Install the required Python packages:

```bash
pip install pandas numpy geopandas shapely matplotlib seaborn scipy statsmodels scikit-learn folium plotly imbalanced-learn jupyter
```

---

# How to Run

1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
```

2. Navigate to the project

```bash
cd <repository-name>
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

or install the packages listed above.

4. Launch Jupyter Notebook

```bash
jupyter notebook
```

5. Open the notebook you wish to explore.

---

# Dataset

The notebooks expect archaeological datasets containing:

- Monument locations
- Geographic coordinates
- Site attributes
- Preservation condition
- Regional information

**Note:** Datasets are not included in this repository due to size and/or research restrictions.

---

# Future Improvements

- Deep learning models
- Automated GIS workflows
- Web GIS dashboard
- Additional spatial statistics
- Explainable AI (SHAP/LIME)
- Interactive archaeological mapping

---

# License

This project is intended for academic and research purposes.

---

# Authors

**Ganesh V**
**Aditya Bhandari**
**Nitin Bhaskar**