# 🏠 California Housing Price Prediction

This project performs an **Exploratory Data Analysis (EDA)** and develops a **Regression Model** to predict the median house value in California districts, using the California Housing dataset from Scikit-Learn.

## 🚀 Project Overview
The goal of this project is to understand the key factors—such as location, house age, and median income—that drive housing costs in California and build a predictive model to estimate these prices with high accuracy.

## 📊 Project Structure

### 1. Imports
* Loading essential libraries for the environment.

### 2. Load Data
* **Data Acquisition:** Loading the dataset directly from scikit-learn.
* **Initial Inspection:** Examining the **shape** of the dataframe, checking **data types**, and verifying that there are no missing values.

### 3. Basic Visualizations
* **Distributions:** Plotting histograms to understand the spread and skewness of each feature.

### 4. Exploratory Data Analysis (EDA)
* **Correlation Analysis:** Using a heatmap to identify `MedInc` (Median Income) as the strongest predictor.
* **Geospatial Visualization:** Mapping latitude and longitude to identify high-price clusters along the coast.

### 5. Model Train and Eval
* **Preprocessing:** Splitting data into 80/20 train/test sets and applying `StandardScaler`.
* **Training:** Implementing models such as **Linear Regression** and **Random Forest Regressor**.
* **Evaluation:** Using metrics like **MAE (Mean Absolute Error)** and **R² Score** to compare performance.

## 🛠️ Tech Stack
* **Python 3.x**
* **Pandas & NumPy:** Data manipulation.
* **Matplotlib & Seaborn:** Data visualization.
* **Scikit-Learn:** Preprocessing and Machine Learning.

## 📈 Results Summary
| Model | MAE | R² Score |
| :--- | :--- | :--- |
| Linear Regression | 0.60 | 0.72 |
| Random Forest | 0.58 | 0.75 |

## ⚙️ Installation & Usage
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/california-housing.git](https://github.com/your-username/california-housing.git)

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt


Developed by Antonio Albaladejo Soriano - [LinkedIn](https://www.linkedin.com/in/antonio-albaladejo-soriano-3133211b7/)
