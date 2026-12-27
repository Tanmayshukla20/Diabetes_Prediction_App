# 🩺 Diabetes Prediction App


![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/ML-Random%20Forest-orange)
![Framework](https://img.shields.io/badge/UI-Streamlit-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

A simple Machine Learning web app built with **Streamlit** that predicts whether a person is likely to have diabetes based on input medical parameters. The model is trained on the **Pima Indians Diabetes Dataset**.

---

## 1. 🚀 Live Demo

Try the application: [Diabetes Prediction App](https://diabetespredictionapp-qjybgkwkuxpfvmf8bmgrjd.streamlit.app/)

## 2. Features

- Interactive Streamlit interface for entering patient measurements.
- Uses eight input features: pregnancies, glucose, blood pressure, skin thickness, insulin, BMI, diabetes pedigree function and age.
- Applies the saved `StandardScaler` to preprocess input values.
- Uses a trained `RandomForestClassifier` to generate a binary prediction.
- Displays whether the model predicts the person as likely or not likely to have diabetes.

## 3. How It Works

1. The user enters the eight health measurements in the Streamlit interface.
2. The application arranges the values in the same feature order used during training.
3. The saved scaler transforms the input values.
4. The Random Forest model predicts the class.
5. Streamlit displays the prediction.

## 4. Model Training

The model was developed using the **Pima Indians Diabetes Dataset**.

| Configuration | Value |
|---|---|
| Dataset | Pima Indians Diabetes Dataset |
| Target column | `Outcome` |
| Model | RandomForestClassifier |
| Preprocessing | StandardScaler |
| Train-test split | 80:20 |
| Random state | 42 |

The dataset is divided into training and testing subsets. The scaler is fitted on the training data and then applied to both training and test data. The trained model and scaler are saved as `model.pkl` and `scaler.pkl` for use by the Streamlit application.

## 5. Model Evaluation

The recorded evaluation on the held-out test set is:

| Metric | Score |
|---|---:|
| Accuracy | 72.08% |
| Precision (diabetes class) | 61% |
| Recall (diabetes class) | 62% |
| F1-score (diabetes class) | 61% |
| Test samples | 154 |

### Confusion Matrix

| | Predicted: No diabetes | Predicted: Diabetes |
|---|---:|---:|
| Actual: No diabetes | 77 | 22 |
| Actual: Diabetes | 21 | 34 |

These results are from the recorded 80:20 train-test split with `random_state=42`. They describe this model's performance on that test split and should not be interpreted as clinical validation.

## 6. Tech Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Data handling | Pandas, NumPy |
| Machine learning | Scikit-learn |
| Model | Random Forest Classifier |
| Preprocessing | StandardScaler |
| Web application | Streamlit |

## 7. Project Structure

diabetes-prediction-app/
│
├── app.py # Streamlit application script
├── model.pkl # Trained ML model (Random Forest)
├── scaler.pkl # StandardScaler for input normalization
├── requirements.txt # Python dependencies
├── diabetes.csv # (optional) Dataset used for training
└── README.md # Project documentation

## 8. Run Locally

### Clone the repository

```bash
git clone <repository-url>
cd Diabetes_Prediction_App
```

### Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch the application

```bash
streamlit run app.py
```


---




