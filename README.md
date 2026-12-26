# Linear Regression Model Comparison
### NumPy (OOP) vs. Scikit-Learn – California Housing Dataset

A comprehensive comparison between a **from-scratch Linear Regression implementation using pure NumPy (Object-Oriented Programming)** and **Scikit-Learn's built-in implementations** using the California Housing dataset.

The project demonstrates the complete machine learning workflow, from data exploration and preprocessing to model training, evaluation, and performance comparison.

---

## 📋 Project Overview

This project walks through the complete machine learning pipeline:

1. **Data Exploration**
2. **Data Cleaning**
3. **Data Preprocessing**
4. **Model Training and Testing**
5. **Model Evaluation and Metrics Comparison**
6. **Final Model Comparison**

The main objective is to understand the differences in **performance, flexibility, implementation, and practicality** between a manually implemented Gradient Descent-based Linear Regression model and Scikit-Learn's optimized implementations.

---

## 📊 Dataset

**Dataset:** California Housing Dataset (`housing.csv`)

The dataset contains information about housing districts in California.

- **Number of Rows:** 20,640
- **Number of Features:** 9
- **Target Variable:** `median_house_value`

### Features Description

| Feature | Description |
|---|---|
| `longitude` | District longitude |
| `latitude` | District latitude |
| `housing_median_age` | Median age of houses |
| `total_rooms` | Total number of rooms |
| `total_bedrooms` | Total number of bedrooms |
| `population` | District population |
| `households` | Number of households |
| `median_income` | Median household income |
| `ocean_proximity` | Categorical feature describing proximity to the ocean |

**Target:**
- `median_house_value` – Median house value in the district.

---

## 🛠️ Tech Stack

The project uses the following technologies and libraries:

- **Python 3** – Main programming language.
- **NumPy** – Building a custom Object-Oriented Linear Regression model using Gradient Descent.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Scikit-Learn** – Data preprocessing, imputation, train-test splitting, evaluation metrics, and built-in regression models.

---

## 📁 Project Structure

```text
Linear-Regression-Comparison/
│
├── housing.csv                  # California Housing dataset
│
├── RegressionComparison.ipynb   # Main Jupyter Notebook
│
└── README.md                    # Project documentation
```

---

## 🚀 How to Run

Follow these steps to run the project locally.

### 1. Clone or Download the Repository

Download the project or clone the repository:

```bash
git clone <repository-url>
```

### 2. Install the Required Libraries

Make sure Python 3 is installed, then run:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Open the Jupyter Notebook

Open the project folder using Jupyter Notebook, JupyterLab, or VS Code.

Open:

```text
RegressionComparison.ipynb
```

### 4. Run the Notebook

Execute all notebook cells sequentially to reproduce the complete workflow and results.

---

## 🔍 Key Steps Implemented

### 1. Data Exploration

The dataset is explored to understand its structure, characteristics, and quality.

Implemented operations include:

- Checking dataset dimensions using `shape`.
- Inspecting data types and structure using `info()`.
- Generating descriptive statistics using `describe()`.
- Checking missing values.
- Exploring unique values.
- Detecting duplicate records.
- Visualizing the distribution of the categorical feature `ocean_proximity`.

### 2. Data Cleaning

The dataset is cleaned to prepare it for machine learning.

Implemented operations include:

- Handling missing values in `total_bedrooms` using median imputation.
- Performing correlation analysis.
- Investigating relationships between numerical features.

### 3. Data Preprocessing

The data is transformed into a suitable format for regression models.

Implemented operations include:

- **One-Hot Encoding:** Converting the categorical feature `ocean_proximity` into numerical features.
- **Feature Scaling:** Applying `StandardScaler` to standardize numerical features.
- **Train-Test Split:** Dividing the dataset into training and testing sets.

### 4. Models Compared

Three different Linear Regression approaches are implemented and evaluated.

| Model | Type | Description |
|---|---|---|
| **OOP + NumPy** | Custom Gradient Descent | Linear Regression implemented from scratch using Object-Oriented Programming and NumPy. |
| **Scikit-Learn LinearRegression** | Ordinary Least Squares | Uses an analytical least-squares solution to estimate model coefficients. |
| **Scikit-Learn SGDRegressor** | Stochastic Gradient Descent | Uses iterative optimization with hyperparameter tuning, including learning rate and L2 regularization. |

### 5. Model Evaluation Metrics

The models are evaluated using four standard regression metrics:

| Metric | Description |
|---|---|
| **MAE** | Mean Absolute Error – Measures the average absolute difference between actual and predicted values. |
| **MSE** | Mean Squared Error – Measures the average squared prediction error. |
| **RMSE** | Root Mean Squared Error – Measures prediction error in the original target units. |
| **R² Score** | Coefficient of Determination – Measures how well the model explains the variance in the target variable. |

These metrics provide a consistent basis for comparing the predictive performance of the models.

---

## 📈 Results Summary

The custom NumPy implementation and Scikit-Learn produced **very similar average predicted house prices**.

### Average Predicted Price Comparison

| Model | Average Predicted Price |
|---|---:|
| **OOP (NumPy)** | ~$200,844 |
| **Scikit-Learn** | ~$201,185 |

The results demonstrate that a manually implemented Linear Regression model can produce predictions comparable to those of a high-level machine learning library when correctly implemented and configured.

*Note: Average predicted prices alone do not determine model accuracy. MAE, MSE, RMSE, and R² should also be considered when comparing predictive performance.*

### Key Takeaways

#### 🧮 OOP + NumPy Implementation

**Advantages:**
- Excellent for understanding the mathematical foundations of Linear Regression.
- Provides complete control over the training process.
- Helps develop a deeper understanding of Gradient Descent.
- Makes it easier to experiment with custom optimization techniques.

**Limitations:**
- Requires careful learning-rate tuning.
- Can be slower on large datasets, especially with Python-level loops.
- Requires manual implementation of regularization and additional functionality.
- Needs more effort for debugging and numerical stability.

#### ⚡ Scikit-Learn Implementation

**Advantages:**
- Uses highly optimized numerical implementations.
- Provides analytical solutions and advanced optimization algorithms.
- Includes built-in regularization and hyperparameter tuning support.
- Integrates easily with preprocessing pipelines.
- Offers a clean and consistent API for machine learning workflows.

**Limitations:**
- Hides some of the mathematical details behind high-level abstractions.
- Provides less direct control over internal implementation details.

---

## 🏁 Conclusion

Building a Linear Regression model from scratch using NumPy is a valuable educational experience. It provides a deeper understanding of the mathematical concepts behind machine learning, particularly Gradient Descent, cost functions, and parameter optimization.

However, **Scikit-Learn is the better choice for practical machine learning applications** because of its:

- Faster and highly optimized execution.
- Better-tested numerical implementations.
- Built-in regularization and optimization algorithms.
- Easy integration with preprocessing and machine learning pipelines.
- Simpler model training, evaluation, and deployment workflows.

### Final Verdict

| Aspect | OOP + NumPy | Scikit-Learn |
|---|---|---|
| Learning Experience | Excellent | Good |
| Implementation Control | High | Moderate |
| Development Speed | Slower | Faster |
| Optimization | Manual | Built-in |
| Practical Applications | Educational / Experimental | Production / Practical |
| Ease of Use | Moderate | Excellent |

**The main takeaway:** Implementing algorithms from scratch helps build a strong understanding of machine learning fundamentals, while Scikit-Learn makes it easier to apply those concepts efficiently in real-world projects.

---

## 👨‍💻 Project Purpose

This project was developed to strengthen practical knowledge of:

- Linear Regression fundamentals.
- Object-Oriented Programming with Python.
- Gradient Descent optimization.
- Data preprocessing and feature engineering.
- Regression evaluation metrics.
- Comparing custom machine learning implementations with industry-standard libraries.

**Thanks for checking out this project!**
