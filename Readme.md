# House Price Prediction

A Machine Learning project where I explore housing data, understand the factors affecting property prices, and develop a model to predict house sale prices.

## About the Project

I started this project to understand how Machine Learning can be applied to real-world problems, particularly regression.

The goal is to predict the sale price of a house using different property characteristics such as its area, quality, location, construction year, and other features.

Rather than directly jumping into model training, I'm following a step-by-step approach, starting with understanding the data and identifying useful patterns.

## Dataset

I'm using the **House Prices – Advanced Regression Techniques** dataset from Kaggle.

[Dataset Link](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

The dataset includes:
- Training data containing house features and actual sale prices.
- Test data for generating predictions.
- Feature descriptions to understand individual columns.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## My Approach

I'm developing the project through the following stages:

### 1. Exploratory Data Analysis
- Understanding the structure and dimensions of the dataset.
- Identifying numerical and categorical variables.
- Analysing missing values.
- Studying distributions of different features.
- Exploring relationships between house features and sale prices.

### 2. Feature Engineering
- Handling missing data.
- Converting and transforming features where required.
- Creating meaningful features from existing columns.
- Preparing data for machine learning models.

### 3. Feature Selection
- Identifying important variables.
- Analysing correlations.
- Removing unnecessary or redundant features where appropriate.

### 4. Model Development
- Building regression models.
- Comparing different algorithms.
- Evaluating model performance.
- Improving predictions through experimentation and hyperparameter tuning.

## Project Structure

```text
House-Price-Prediction/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── data_description.txt
│
├── notebook/
│   └── 01_EDA.ipynb
│
├── .gitignore
└── README.md
```

*Note: Dataset files are stored locally and are not uploaded to this repository.*

## Getting Started

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/House-Price-Prediction.git
```

Move into the project directory:

```bash
cd House-Price-Prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
.\venv\Scripts\Activate.ps1
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy statsmodels jupyter notebook ipykernel xgboost
```

Download the dataset from Kaggle and place the files inside the `data/` folder.

Open the notebook:

```bash
jupyter notebook
```

## Current Progress

- [x] Project setup
- [x] Dataset downloaded
- [ ] Exploratory Data Analysis
- [ ] Feature Engineering
- [ ] Feature Selection
- [ ] Model Development
- [ ] Model Evaluation
- [ ] Final Predictions

## Learning Objective

Through this project, I aim to strengthen my understanding of data preprocessing, feature engineering, regression algorithms, and the complete Machine Learning workflow.

---

**Project Status:** In Progress