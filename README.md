# Phishing URL Detection Using Machine Learning

## 📌 Project Overview
This project focuses on detecting phishing URLs using Machine Learning techniques. It analyzes the lexical characteristics of a URL and classifies it as **Legitimate** or **Phishing** without accessing the actual webpage.

The system uses multiple ML classifiers and selects Random Forest as the best-performing model based on its evaluation results.

## 🎯 Objectives
- Detect malicious and phishing URLs.
- Extract 27 numerical features from URL strings.
- Train and compare multiple ML classification algorithms.
- Evaluate model performance using standard metrics.
- Provide a command-line tool for URL prediction.

## 🛠️ Technologies Used
- **Python 3** – Programming language
- **Scikit-learn** – Machine Learning models
- **Pandas & NumPy** – Data processing
- **Matplotlib** – Data visualization
- **Joblib** – Model storage
- **Git & GitHub** – Version control

## 🤖 Machine Learning Models
The project compares four classification algorithms:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting

**Selected Model:** Random Forest

## 📊 Performance Results

| Metric | Random Forest |
|---|---:|
| Accuracy | 98.69% |
| Precision | 98.70% |
| Recall | 98.70% |
| F1-Score | 98.70% |
| ROC-AUC | 0.999 |

*Note: Results are based on a synthetically generated dataset and may differ on real-world data.*

## 📂 Project Structure

```text
Phishing-URL-Detection/
│
├── data/
│   └── urls.csv
│
├── src/
│   ├── generate_dataset.py
│   ├── features.py
│   ├── train.py
│   ├── predict.py
│   └── make_report.py
│
├── models/
│   └── best_model.joblib
│
├── results/
│   ├── metrics.json
│   ├── figures/
│   └── error_analysis
│
└── report/
    └── Capstone_Report.pdf
```

## ⚙️ How to Run

**1. Clone the repository**
```bash
git clone <repository-url>
cd Phishing-URL-Detection
```

**2. Install dependencies**
```bash
pip install pandas numpy scikit-learn matplotlib joblib
```

**3. Train the model**
```bash
python src/train.py
```

**4. Predict a URL**
```bash
python src/predict.py https://www.google.com
```

The system displays the prediction as LEGITIMATE or PHISHING along with its phishing probability.

## ⚠️ Limitations
- Uses a synthetically generated dataset.
- Relies only on URL-based lexical features.
- Does not analyze webpage content, DNS or WHOIS information.
- May be vulnerable to carefully crafted adversarial URLs.
- Requires periodic model retraining.

## 🚀 Future Improvements
- Train using real-world phishing datasets.
- Integrate DNS and domain-age analysis.
- Implement deep learning models (CNN/LSTM).
- Develop a browser extension or REST API.
- Integrate SHAP for individual prediction explanations.

## 👨‍💻 Author
**Rounak**  
Roll Number: 2401010069  
B.Tech – Computer Science and Engineering  
K.R. Mangalam University

**Course:** AI in Cyber Security
