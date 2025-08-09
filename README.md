# Garment Employee Performance Prediction

Predict and analyze garment industry employee productivity using advanced machine learning models and interactive web applications.

---

## 🧩 Project Overview

This project leverages real-world data from a garment manufacturing company to predict employee performance and productivity. By applying data cleaning, feature engineering, and multiple regression algorithms, it provides insights into what drives productivity and enables data-driven HR decisions.

- **Data Source:** [garments_worker_productivity.csv](https://github.com/VIBHUBARFANIPANDEY007/Garment_Employee_Performance_Prediction/blob/master/garments_worker_productivity.csv)  
- **Tech Stack:** Python, Flask, scikit-learn, XGBoost, pandas, NumPy, Jupyter Notebook

---

## 📂 Repository Structure

```
Garment_Employee_Performance_Prediction/
├── Employee_Performance_Prediction.ipynb  # Main Jupyter Notebook for EDA & Modeling
├── Training/
│   └── Employee_Performance_Prediction.ipynb  # Training notebook
├── app.py  # Flask web application
├── templates/
│   └── ...  # HTML templates for Flask app
├── garments_worker_productivity.csv  # Dataset
├── model.pkl  # Trained XGBoost model
├── tempCodeRunnerFile.py  # Temporary file
├── .gitignore
└── README.md
```

---

## 🚀 Features

- 📊 **Exploratory Data Analysis:** Visualizations and statistics to understand the dataset.
- 🏗️ **Data Preprocessing:** Handles missing values, encodes categorical features, and performs feature engineering (e.g., extracting month from date).
- 🤖 **Model Training and Evaluation:** Compares Linear Regression, Random Forest, and XGBoost; XGBoost achieves the best R² score (~0.51).
- 💾 **Model Serialization:** Best model is saved as `model.pkl`.
- 🌐 **Web App Interface:** User-friendly Flask application to make predictions on new data.

---

## 🧑‍💻 How It Works

### 1. Data Preparation

- Initial shape: 1197 rows × 15 columns
- Handles missing values (notably in `wip`), encodes categorical columns (`quarter`, `department`, `day`), and extracts new features.

### 2. Feature Engineering

- Drops unnecessary features (`wip`, raw `date`)
- Converts `date` to `month`
- Standardizes department names

### 3. Modeling & Results

- **Algorithms Compared:**  
  - Linear Regression  
  - Random Forest  
  - XGBoost (best R²: 0.51)
- **Metrics:** MSE, MAE, R²
- **Selected Features:**  
  `quarter`, `department`, `day`, `team`, `targeted_productivity`, `smv`, `over_time`, `incentive`, `idle_time`, `idle_men`, `no_of_style_change`, `no_of_workers`, `month`

### 4. Deployment

- The trained model is integrated into a Flask app (`app.py`) for easy, interactive prediction.

---

## 📈 Sample EDA Insights

- **Correlation Heatmap:** Visualizes feature relationships.
- **Class Balance:** Distribution of productivity across quarters, departments, and days.
- **Descriptive Statistics:** Means, standard deviations, and outlier detection.

---

## 🏃 Getting Started

### Clone the repository

```bash
git clone https://github.com/VIBHUBARFANIPANDEY007/Garment_Employee_Performance_Prediction.git
cd Garment_Employee_Performance_Prediction
```

### Install dependencies

```bash
pip install -r requirements.txt
# or manually: pip install numpy pandas scikit-learn xgboost flask matplotlib seaborn
```

### Run the Flask app

```bash
python app.py
# Go to http://127.0.0.1:5000/ in your web browser
```

---

## 📝 Example Usage

- Upload or enter new employee data via the web app.
- The app preprocesses input, applies the trained model, and displays predicted productivity.

---

## 📚 Notebooks

- [Employee_Performance_Prediction.ipynb](https://github.com/VIBHUBARFANIPANDEY007/Garment_Employee_Performance_Prediction/blob/master/Employee_Performance_Prediction.ipynb)  
  Contains full data cleaning, EDA, modeling, and result comparison.
- [`Training/Employee_Performance_Prediction.ipynb`](https://github.com/VIBHUBARFANIPANDEY007/Garment_Employee_Performance_Prediction/blob/master/Training/Employee_Performance_Prediction.ipynb)  
  Additional training and experiment notebook.

---

## 📊 Dataset

- `garments_worker_productivity.csv` from Kaggle
- Features include: department, team, productivity targets, SMV, overtime, incentives, idle times, style changes, and actual productivity.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.  
Feel free to fork the repo and submit a pull request!

---

## 📄 License

No explicit license specified. Contact the author for usage permissions.

---

## 👤 Author

[VIBHUBARFANIPANDEY007](https://github.com/VIBHUBARFANIPANDEY007)

---
**Enjoy exploring, analyzing, and predicting garment employee performance!**
