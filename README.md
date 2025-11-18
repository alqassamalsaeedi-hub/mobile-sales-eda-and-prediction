# 📱 Mobile Price Analysis & Prediction  
Comprehensive Exploratory Data Analysis (EDA), Visualization, and Machine Learning Model to predict mobile phone prices.

---

## 📌 Project Overview  
This project aims to understand the factors that influence mobile phone prices using:  
- **Data Cleaning & Preprocessing**  
- **Exploratory Data Analysis (EDA)**  
- **Advanced Visualizations**  
- **Model Training & Evaluation**  
- **Price Prediction**

We analyze the dataset to uncover relationships between features like RAM, storage, camera quality, battery, brand, and final price.



## 📁 Dataset  
The dataset contains information about mobile phones, such as:  
- Brand  
- Price (USD)  
- RAM & Storage  
- Battery Capacity  
- Camera Specs  
- Screen Size  

---

## 🧼 Data Cleaning  
Cleaning steps performed:  
- Handling missing values 
- normalization
- drop the useless columns
- Removing duplicates   
- Converting data types   

---

## 🔍 Exploratory Data Analysis (EDA)

Key questions answered:  
- Which brands are the most expensive?  
- How does RAM or storage affect price?  
- Do newer phones cost more?  
- What features contribute most to price?  



## 📈 Machine Learning — Price Prediction  

### Models Used:
- Linear Regression  
- Random Forest Regressor  

### Metrics Evaluated:
- RMSE  
- MAE  
- R² Score  

---

## 🧪 How to Run the Project

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/mobile-price-analysis.git
cd mobile-price-analysis

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the notebook
jupyter notebook

📁 mobile-price-analysis
│── data/
│   └── Mobile Price Prediction Datatset.csv
│── notebooks/
│   └── project.ipynb
│── README.md
│── requirements.txt

🏁 Conclusion

This project provides a full data science workflow from raw data → insights → model → prediction.
Useful for business analytics, price strategy optimization, and understanding market trends in smartphones.