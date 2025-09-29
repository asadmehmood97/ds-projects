# 📊 Data Science Projects Repository

Welcome to my Data Science Portfolio Repository 🚀.

This repository showcases a collection of end-to-end data science projects, each demonstrating practical applications of machine learning, predictive modeling, and analytics workflows.

The projects here are designed to:

>**1. 🧠 Explore real-world datasets through Exploratory Data Analysis (EDA)**
>
>**2. 📈 Build and evaluate machine learning models**
>
>**3. ⚡ Apply ensemble learning and boosting methods**
>
>**4. 🔬 Demonstrate reproducible research with well-documented workflows**

## 📂 Repository Structure

Each project folder contains:

>**1. 📑 README.md → Project-specific documentation**
>
>**2. 📊 Analysis/ → Source code, Jupyter notebooks, and modeling workflow**
>
>**3. 📂 dataset/ → Raw or processed datasets used in analysis**
>
>**4. 🖼 Images/ → Visualizations, graphs, and comparative model results**
>
>**5. 📜 requirements.txt → Python dependencies**

## 📌 Projects Overview

### 1.🔹 AQI Prediction

> **Title:** Forecasting Air Quality Index Utilizing Ensemble and Boosting Regression Models with Hyperparameter Tuning  
>
> **Description:** This project predicts the Air Quality Index (AQI) using multiple regression models, ensemble techniques, and boosting algorithms.  
>
> **Dataset:** `air-quality-dataset-India.csv`  
>
> **Highlights:**
>
> 1. Data preprocessing & exploratory data analysis (EDA)  
> 2. Implementation of multiple regression models (Linear Regression, Random Forest, Gradient Boosting, etc.)  
> 3. Hyperparameter tuning using GridSearchCV & RandomizedSearchCV  
> 4. Comparative performance evaluation of models  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn` → Data visualization  
>   - `scikit-learn`, `scipy` → Regression & ML workflows  

### 2. 🔹 Alzheimer's Disease Data Analysis
> **Title:** Investigating Alzheimer’s Disease Characteristics Using Statistical and Machine Learning Techniques  
>
> **Description:** This project analyzes Alzheimer’s disease data to explore correlations between patient characteristics and diagnosis using statistical methods, clustering, and logistic regression.  
>
> **Dataset:** `project_data.csv`  
>
> **Highlights:**
>
> 1. Data preprocessing (categorical conversion, row removal, missing value handling)  
> 2. Descriptive statistics with summary tables and visualizations (boxplots, histograms, scatterplots)  
> 3. Clustering algorithms (K-Means, Hierarchical) with visualization  
> 4. Logistic regression modeling and performance evaluation  
> 5. Model validation with cross-validation techniques  
>
> **Technologies Used**
>
> - **Programming Language:** R  
>
> - **Core Libraries/Packages:**  
>   - `tidyverse`, `dplyr`, `tidyr` → Data manipulation  
>   - `ggplot2`, `GGally` → Data visualization  
>   - `cluster`, `factoextra` → Clustering  
>   - `caTools`, `car`, `glmnet`, `caret` → Logistic regression & model evaluation  

### 3. 🔹 Anomalous Behavior Detection in Bitcoin Blockchain
> **Title:** Comparative Analysis of Anomaly Detection in Bitcoin Blockchain Using Machine Learning  
>
> **Description:** This project detects anomalous behavior in the Bitcoin blockchain using machine learning methods such as Isolation Forest, Autoencoder, K-Means, GMM, and One-Class SVM.  
>
> **Dataset:** Collected from `bigquery-public-data.bitcoin_blockchain.blocks` and `bigquery-public-data.bitcoin_blockchain.transactions`  
>
> **Highlights:**
>
> 1. Visualization of key features (Blocks, Transactions, Output Satoshis)  
> 2. Anomaly detection using Isolation Forest with result visualization  
> 3. Clustering analysis with K-Means and cluster visualization  
> 4. Autoencoder-based anomaly detection and performance evaluation  
> 5. One-Class SVM for anomaly detection and effectiveness assessment  
> 6. Comparative performance evaluation using F1-score, silhouette score, AIC, BIC, etc.  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `numpy`, `pandas` → Data manipulation  
>   - `matplotlib`, `seaborn` → Visualization  
>   - `scikit-learn`, `scipy` → Machine learning & evaluation  
>   - `tensorflow` → Autoencoder implementation  

### 4. 🔹 Biodiversity Analysis: Species Richness from 7 Taxonomic Groups
> **Title:** Investigating Species Richness Across Seven Taxonomic Groups Using Statistical Analyses  
>
> **Description:** This project analyzes species richness across seven taxonomic groups, applying univariate analysis, hypothesis testing, regression, and feature selection to uncover patterns and trends.  
>
> **Dataset:** `proportional_species_richness_V2.csv`  
>
> **Highlights:**
>
> 1. Univariate analysis of species richness for Vascular Plants, Isopods, Macromoths, Dominant Land Class, Easting, and Northing  
> 2. Hypothesis testing using T-Test and Wilcoxon Signed-Rank Test  
> 3. Linear regression: simple and multiple regression for predicting species richness  
> 4. Feature selection using p-values and AIC via stepwise backward elimination  
> 5. Temporal analysis of species richness trends across periods  
>
> **Technologies Used**
>
> - **Programming Language:** R  
>
> - **Core Libraries/Packages:** R base packages and statistical analysis functions  

### 5. 🔹 Covid-19 Cases Classification Using Ensemble Learning & Artificial Neural Networks
> **Title:** Classifying Covid-19 Cases Using Ensemble Learning Classifiers and Artificial Neural Networks  
>
> **Description:** This project classifies Covid-19 cases using Random Forest, Gradient Boosting, and Artificial Neural Networks, with preprocessing and evaluation to ensure accurate predictions.  
>
> **Dataset:** `corona-dataset.csv`  
>
> **Highlights:**
>
> 1. Data cleaning: handling null values and dropping unnecessary columns  
> 2. Exploratory Data Analysis (EDA) for feature understanding  
> 3. Data preprocessing: encoding categorical variables, feature extraction, and addressing class imbalance using SMOTE  
> 4. Model training and evaluation: Random Forest, Gradient Boosting, and ANN  
> 5. Performance comparison using classification report, confusion matrix, F1 score, and ROC curve  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn` → Visualization  
>   - `scikit-learn`, `imbalanced-learn` → Machine learning & preprocessing  
>   - `keras`, `tensorflow` → Artificial Neural Networks  

### 6. 🔹 Optimization of Credit Risk Assessment Using Advanced Machine Learning
> **Title:** Optimizing Credit Risk Assessment with Multiple Machine Learning Models and Hyperparameter Tuning  
>
> **Description:** This project optimizes multiple machine learning models for credit risk assessment, including Decision Tree, Logistic Regression, KNeighbors, Random Forest, CatBoost, and XGBoost, with hyperparameter tuning and performance evaluation.  
>
> **Dataset:** `credit_risk_dataset.csv`  
>
> **Highlights:**
>
> 1. Exploratory Data Analysis (EDA) for data insights  
> 2. Data preprocessing: handling nulls, duplicates, outliers, and designing scaling pipelines for categorical and numerical features  
> 3. Model training and evaluation: Decision Tree, Logistic Regression, KNeighbors, Random Forest, XGBoost, CatBoost  
> 4. Hyperparameter tuning for Random Forest, XGBoost, and CatBoost  
> 5. Performance comparison using classification report, confusion matrix, F1 score, ROC curve, and precision-recall curve  
> 6. Feature importance analysis  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn`, `plotly` → Visualization  
>   - `scikit-learn` → Machine learning, preprocessing, and evaluation  
>   - `xgboost`, `catboost` → Gradient boosting models  

### 7. 🔹 Predictive Modeling of Cardiovascular Disease Using Supervised ML
> **Title:** Heart Disease Prediction Using Multiple Supervised Machine Learning Classifiers  
>
> **Description:** This project predicts cardiovascular disease using Logistic Regression, KNeighbors, Random Forest, SVM, and XGBoost classifiers, with preprocessing and performance evaluation.  
>
> **Dataset:** `heart.csv`  
>
> **Highlights:**
>
> 1. Exploratory Data Analysis (EDA) for data insights  
> 2. Data preprocessing: handling nulls, duplicates, outliers, and designing scaling pipelines  
> 3. Model training and evaluation: Logistic Regression, KNeighbors, Random Forest, SVM, XGBoost  
> 4. Performance comparison using classification report, confusion matrix, F1 score, ROC curve, and precision-recall curve  
> 5. Feature importance analysis  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn`, `plotly` → Visualization  
>   - `scikit-learn` → Machine learning, preprocessing, and evaluation  
>   - `xgboost` → Gradient boosting classifier  

### 8. 🔹 Predictive Modeling of Energy Consumption Using RNN Time Series Models
> **Title:** Forecasting Energy Consumption with LSTM and GRU Recurrent Neural Networks  
>
> **Description:** This project predicts future energy consumption using historical data and recurrent neural networks, including LSTM and GRU, to capture temporal patterns and trends.  
>
> **Dataset:** `household_consumption_data.csv`  
>
> **Highlights:**
>
> 1. Exploratory Data Analysis (EDA) for energy consumption trends  
> 2. Data preprocessing: handling missing values, resampling, feature scaling, sequence generation, and reshaping  
> 3. Model training with LSTM and GRU recurrent neural networks  
> 4. Performance evaluation using Mean Squared Error (MSE), Mean Absolute Error (MAE), and R² score  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `seaborn`, `plotly` → Visualization  
>   - `scikit-learn` → Data preprocessing and evaluation  
>   - `statsmodels` → Time series analysis  
>   - `tensorflow` → LSTM and GRU implementation  

### 9. 🔹 MBTI Personality Predictor Using Machine Learning & NLP
> **Title:** Predicting MBTI Personality Types from Tweets Using Machine Learning and NLP  
>
> **Description:** This project predicts MBTI personality types based on individuals' recent tweets, analyzing linguistic patterns and communication styles using various machine learning classifiers.  
>
> **Dataset:** `twitter-mbit.csv`  
>
> **Highlights:**
>
> 1. Exploratory Data Analysis (EDA) for tweet and personality insights  
> 2. Text preprocessing: URL removal, punctuation stripping, lowercasing, lemmatization, and MBTI word filtering  
> 3. Feature engineering: Label encoding, CountVectorizer, TF-IDF transformation, and data splitting  
> 4. Model training and evaluation: Logistic Regression, KNeighbors, Decision Tree, Random Forest, XGBoost, Gradient Descent  
> 5. Model comparison across MBTI axes (IE, NS, TF, JP)  
> 6. Classification performance assessment using linguistic features and axis-based indicators  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn`, `wordcloud` → Visualization  
>   - `nltk` → Text preprocessing and NLP  
>   - `scikit-learn` → Machine learning and evaluation  
>   - `xgboost` → Gradient boosting classifier  

### 10. 🔹 Data-Driven HR Optimization Using Machine Learning & Hyperparameter Tuning
> **Title:** Predicting Employee Attrition and Optimizing HR Strategies Using Machine Learning  
>
> **Description:** This project predicts employee attrition and identifies key factors affecting turnover using machine learning models, enabling data-driven HR strategies to improve retention and workforce stability.  
>
> **Dataset:** `HR_capstone_dataset.csv`  
>
> **Highlights:**
>
> 1. Descriptive statistics for workforce data insights  
> 2. Exploratory Data Analysis (EDA)  
> 3. Model training and evaluation: Logistic Regression, Decision Tree, Random Forest  
> 4. Feature engineering and selection for predictive modeling  
> 5. Model comparison and performance evaluation  
> 6. Feature importance analysis for actionable HR insights  
>
> **Technologies Used**
>
> - **Programming Language:** Python 3.8+  
>
> - **Core Libraries:**  
>   - `pandas`, `numpy` → Data manipulation  
>   - `matplotlib`, `seaborn` → Visualization  
>   - `scikit-learn` → Machine learning and evaluation  
>   - `xgboost` → Gradient boosting classifier  
>   - `pickle` → Model serialization  

## 🚀 Getting Started

> To run any project:
>
> Clone the repository
>
> git clone https://github.com/asadmehmood97/ds-projects.git

## Set up a virtual environment (recommended):

>python -m venv venv
>
>source venv/bin/activate   # Mac/Linux
>
>\Scripts\activate      # Windows
>
> Install dependencies:
>
> pip install -r requirements.txt