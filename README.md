# California House Price Prediction using XGBoost

This project implements a Machine Learning model to predict the median house value for California districts based on demographic, geographical, and household features. The model is built using **XGBoost Regressor**, trained on the standard **California Housing Dataset** from `scikit-learn`.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Details](#-dataset-details)
- [Libraries & Technologies](#-libraries--technologies)
- [Workflow](#-workflow)
- [Model Performance](#-model-performance)
- [Getting Started](#-getting-started)
- [Repository Structure](#-repository-structure)

---

## 🔍 Project Overview
Predicting house prices is a classic regression problem in Machine Learning. In this project, we explore the California Housing Dataset, conduct exploratory data analysis (EDA), visualize correlations, split the data, and train an **XGBoost Regressor** to predict house values. 

---

## 📊 Dataset Details
The model is trained on the **California Housing Dataset**, which contains **20,640 instances** and **8 features** derived from the 1990 U.S. census.

### Feature Attributes:
1. **MedInc**: Median income in block group (expressed in tens of thousands of US Dollars).
2. **HouseAge**: Median house age in block group.
3. **AveRooms**: Average number of rooms per household.
4. **AveBedrms**: Average number of bedrooms per household.
5. **Population**: Block group population.
6. **AveOccup**: Average number of household members.
7. **Latitude**: Block group latitude.
8. **Longitude**: Block group longitude.

### Target Attribute:
* **prices (MedHouseVal)**: Median house value for California districts, expressed in hundreds of thousands of dollars ($100,000).

---

## 🛠️ Libraries & Technologies
The project relies on standard Python scientific and machine learning libraries:
* **Python 3**
* **NumPy** & **Pandas** for data manipulation and preprocessing.
* **Matplotlib** & **Seaborn** for data visualization.
* **Scikit-Learn** for dataset retrieval, data splitting, and evaluation metrics.
* **XGBoost** for gradient-boosted decision trees regression.

---

## ⚙️ Workflow

The project follows a structured machine learning pipeline:

```mermaid
graph TD
    A[Fetch California Housing Dataset] --> B[Data Preprocessing & Null Check]
    B --> C[Exploratory Data Analysis & Correlation Heatmap]
    C --> D[Splitting Data into Features & Target]
    D --> E[Train-Test Split - 80:20 Ratio]
    E --> F[Model Training - XGBoost Regressor]
    F --> G[Model Evaluation - Train & Test Predictions]
```

1. **Import Dependencies**: Load NumPy, Pandas, Matplotlib, Seaborn, Scikit-Learn, and XGBoost.
2. **Import & Load Dataset**: Fetch the California housing dataset and load it into a Pandas DataFrame.
3. **Exploratory Data Analysis (EDA)**: Inspect the shape, statistics (`describe()`), and check for missing values (there are none).
4. **Correlation Analysis**: Compute the correlation matrix and plot a Seaborn heatmap to observe relationships between features.
5. **Train-Test Split**: Partition the features ($X$) and target ($Y$) into training (80%) and testing (20%) subsets with a random state for reproducibility.
6. **Model Training**: Instantiate and fit the `XGBRegressor` on the training dataset.
7. **Evaluation**: Predict house prices on both the training and testing sets, measuring performance using R-squared ($R^2$) score and Mean Absolute Error (MAE).

---

## 📈 Model Performance

The XGBoost model achieves strong prediction performance, with the following results:

| Split | R² Score (R-squared) | Mean Absolute Error (MAE) |
| :--- | :---: | :---: |
| **Training Data** | **0.9472** | **0.1889** |
| **Testing Data** | **0.8371** | **0.3079** |

*Note: R² score of ~0.837 on test data indicates that about 83.7% of the variance in California house prices is predictable from the given features.*

---

## 🚀 Getting Started

To run this notebook locally, follow these steps:

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/california-house-price-prediction.git
cd california-house-price-prediction
```

### 2. Install Dependencies
Make sure you have Python installed. You can install all required packages via pip:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost notebook
```

### 3. Open the Jupyter Notebook
Run the following command to start Jupyter:
```bash
jupyter notebook
```
Click and open the notebook file [`House_Price_Prediction.ipynb`](file:///d:/ML%20Projects/3.%20House%20Price%20Prediction/House_Price_Prediction.ipynb) to view and run the cells.

---

## 📂 Repository Structure
```
├── House_Price_Prediction.ipynb  # Jupyter Notebook with dataset EDA, training, and evaluation
└── README.md                     # Project documentation
```

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
