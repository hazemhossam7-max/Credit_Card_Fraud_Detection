## 💳 Credit Card Fraud Detection

This project detects fraudulent credit card transactions using machine learning models. The dataset is highly imbalanced, requiring techniques like resampling to improve performance.

### 📂 Dataset
- Credit card transaction dataset (Kaggle).
- Features include transaction amount, anonymized variables, and fraud labels.

### 🔍 Methodology
1. **Data Preprocessing**:
   - Handling missing values and scaling transaction features.
   - Splitting dataset into train/test sets.
2. **Imbalanced Data Handling**:
   - SMOTE oversampling to balance fraud and non-fraud cases.
3. **Model Training**:
   - Logistic Regression, Random Forest, and Gradient Boosting.
4. **Evaluation**:
   - Accuracy, precision, recall, F1-score.
   - Confusion matrix and ROC curve.

### 🛠️ Tech Stack
- Python (Pandas, NumPy, Scikit-learn, Imbalanced-learn)
- Matplotlib & Seaborn for visualization

### 🚀 How to Run
1. Clone repository
2. Install dependencies: `pip install -r requirements.txt`
3. Run the notebook to train and test fraud detection models
