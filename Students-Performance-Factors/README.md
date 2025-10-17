# 🎯 Student Performance Factors Analysis

## 🧠 Overview
This project analyzes factors influencing student performance using real-world data.  
It studies how demographics, social context, and academic behavior impact student outcomes.  
The workflow covers data preprocessing, feature engineering, modeling, and evaluation.

---

## 🎯 Objectives
- Identify key factors affecting student results  
- Clean and prepare data for analysis  
- Train and evaluate predictive models  
- Visualize trends and insights for better understanding  

---

## 📊 Dataset
**Name:** Student Performance Factors  
**Content Includes:**
- Student demographics (gender, age, parental education)  
- Study habits (study hours, internet usage)  
- Academic performance (scores, grades)  
- Environmental factors (school support, family background)

---

## ⚙️ Steps and Workflow

### 1. Data Loading
- Load dataset using Pandas  
- Check structure, types, and null values  

### 2. Data Cleaning and Encoding
- Handle missing values  
- Encode categorical columns  

### 3. Feature Scaling and Splitting
- Scale numerical features  
- Split data into training and testing sets  

### 4. Model Training
- Train models such as:
  - Linear Regression  
  - Random Forest  
  - Gradient Boosting
  - XGBoost  
  - Polynomial Regression  
- Evaluate with RMSE, MAE, and R²  

### 5. Visualization
- Correlation heatmaps  
- Histograms  
- Feature importance plots  


## 📈 Results
- Polynomial Regression achieved the highest R² and lowest RMSE & Mean Absolute Error
- Study time, parental education, and school support showed strong influence  
- Visuals confirmed the correlation between preparation and final performance  

---

## 💻 Requirements
Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/student-performance-factors.git
   ```
2. Open the notebook:
   ```bash
   jupyter notebook student-performance-factors_insights.ipynb
   ```
3. Run all cells sequentially.


## 👤 Author
**Mosap Abdel-Ghany**  
AI Engineer | Data Scientist | Data Analyst  
[LinkedIn](https://www.linkedin.com) | [GitHub](https://github.com)
