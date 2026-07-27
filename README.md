# Financial Fraud Detection System

A machine learning system to detect fraudulent transactions in real‑time using XGBoost. Built for banks and financial institutions, the system analyses transaction patterns — amount, location, merchant risk, card status, and time — and outputs a fraud probability score.

---

## 📁 Repository Structure

├── Cards_Data.csv                   # Card details (type, network, limit, status)
├── Cusmtomer_data.csv               # Customer demographics (age, income, occupation)
├── merchant_table.csv               # Merchant details (category, risk level, rating)
├── Transaction_Data_250k.csv        # Main transactions (250k records)
├── Merging.ipynb                    # Merge all tables into one dataset
├── FeatureEng.ipynb                 # Feature engineering (time, location, tenure)
├── Data_Preperation.ipynb           # Preprocessing and cleaning
├── Training.ipynb                   # Model training (XGBoost)
├── Testing.ipynb                    # Model evaluation on test set
├── Visualisation.ipynb              # Exploratory data analysis
├── Deploy.ipynb                     # Gradio web app deployment
├── Final_model.pkl                  # Trained XGBoost model
├── preprocessor.pkl                 # Fitted preprocessor (scaling + encoding)
├── requirements.txt                 # Python dependencies
├── plots/                           # Visualisation outputs (EDA, feature importance)
└── README.md                        # This file

---

## 📊 Dataset

The dataset is a synthetic Indian banking transactions dataset from Kaggle, created for privacy and regulatory compliance. It contains:

- 250,000 transactions
- 4 tables: Customer, Card, Merchant, Transaction
- Features used: amount, payment channel, device, card type/status, merchant category/risk, customer tenure, location, time period, and more.

---

## ⚙️ Model & Pipeline

- Algorithm: XGBoost (classification)
- Preprocessing: One‑hot encoding + StandardScaler
- Class imbalance: Handled with scale_pos_weight
- Threshold tuning: Optimised for recall (0.35 threshold)
- Performance: Validation recall ~83%

---

## 🚀 Live Demo

A working version is deployed on Hugging Face Spaces:

https://ShreyasAI-financialfraudfinal.hf.space

---

## 🛠️ How to Run Locally

There are two ways to run this project locally:

### Method 1: Quick Start (Use Pre‑processed Files)

If you want to skip the data merging and feature engineering steps and go straight to training/testing:

1. Clone the repository
   git clone https://github.com/yourusername/financial-fraud-detection.git
   cd financial-fraud-detection

2. Install dependencies
   pip install -r requirements.txt

3. Open and run these notebooks in order:
   - Training.ipynb
   - Testing.ipynb
   - Deploy.ipynb (to launch the web app)

### Method 2: Full Pipeline (From Raw Data)

If you want to run the entire pipeline from raw data to deployment:

1. Clone the repository
   git clone https://github.com/yourusername/financial-fraud-detection.git
   cd financial-fraud-detection

2. Install dependencies
   pip install -r requirements.txt

3. Download the raw dataset from Kaggle:
   https://www.kaggle.com/datasets/your-dataset-link

4. Place the raw CSV files in the project folder:
   - Cards_Data.csv
   - Cusmtomer_data.csv
   - merchant_table.csv
   - Transaction_Data_250k.csv

5. Run the notebooks in this exact order:
   - Merging.ipynb        → Merge all tables into one dataset
   - FeatureEng.ipynb     → Feature engineering
   - Data_Preperation.ipynb → Preprocessing and cleaning
   - Visualisation.ipynb  → Exploratory data analysis
   - Training.ipynb       → Train the XGBoost model
   - Testing.ipynb        → Evaluate on test set
   - Deploy.ipynb         → Launch the Gradio web app

---

## 📄 License

This project is released under the MIT License.

---

## 👤 Author

Shreyas Shahi
