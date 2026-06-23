# Phishing Website Detection Using Machine Learning

## Project Overview

This project detects whether a website URL is Legitimate or Phishing using Machine Learning techniques.

The system analyzes URL features and predicts the result using a trained Random Forest model. This helps users identify suspicious websites and avoid phishing attacks.

---

## Live Demo

https://phishing-detector-aswini.streamlit.app

---

## Features

- Real-Time URL Analysis
- Phishing Website Detection
- Legitimate Website Detection
- User-Friendly Web Interface
- Machine Learning Based Prediction
- Fast and Accurate Results

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Streamlit
- GitHub

---

## Machine Learning Algorithm Used

### Random Forest Classifier

Random Forest is an ensemble machine learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

It was used to classify websites as:

- Legitimate Website
- Phishing Website

The trained Random Forest model was saved and deployed using Streamlit for real-time predictions.

---

## Project Workflow

1. Load Phishing Website Dataset
2. Perform Data Preprocessing
3. Select URL-Based Features
4. Train Random Forest Model
5. Evaluate Model Performance
6. Save Trained Model (model.pkl)
7. Build Streamlit Web Application
8. Accept User URL Input
9. Extract URL Features
10. Predict Website Status
11. Display Final Result

---

## Project Files

- Phishing_Detection_Dataset.csv
- app.py
- model.pkl
- requirements.txt
- phishing website detection code.ipynb
- phishing url detection presentation.pdf
- phishing url detection documentation.pdf

---

## How To Run

### Install Required Packages

```bash
pip install -r requirements.txt
```

### Run Streamlit Application

```bash
streamlit run app.py
```

---

## Live Application

Click the link below to test the project:

https://phishing-detector-aswini.streamlit.app

---

## Expected Output

### Input

User enters a website URL.

Example:

https://www.google.com

https://banking-verification-alert.com/login

⁠
https://paypal-security-check-login.com⁠https://banking-verification-alert.com/login⁠https://secure-login-update-account.com⁠

### Output

Legitimate Website

OR

Phishing Website

---

## Repository Structure

```text
PHISHING-WEBSITE-DETECTION
│
├── app.py
├── model.pkl
├── requirements.txt
├── Phishing_Detection_Dataset.csv
├── phishing website detection code.ipynb
├── phishing url detection presentation.pdf
├── phishing url detection documentation.pdf
└── README.md
```

---

## Conclusion

This project successfully detects phishing websites using the Random Forest Machine Learning algorithm. The trained model was deployed using Streamlit, allowing users to enter a URL and instantly receive a prediction indicating whether the website is legitimate or phishing.
