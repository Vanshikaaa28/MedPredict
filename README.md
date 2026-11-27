# MedPredict – Maternal & Fetal Health Prediction

MedPredict is a machine learning web app that helps spot health risks during pregnancy early. It predicts a mother's **pregnancy risk level** from basic health readings and classifies **fetal health** from cardiotocogram (CTG) data.

> ⚠️ MedPredict is an academic project and a screening aid only. It is **not** a medical diagnosis tool.

<p align="center">
  <img src="./graphics/about%20us.png" alt="About page" width="400"/>
  <img src="./graphics/preganancy_risk_Prediction.png" alt="Pregnancy risk prediction" width="400"/>
</p>
<p align="center">
  <img src="./graphics/fetal_health_prediction.png" alt="Fetal health prediction" width="400"/>
</p>

---

## Features

### 1. Pregnancy Risk Prediction
Enter basic health readings (age, diastolic blood pressure, blood sugar, body temperature and heart rate) and the model predicts the risk level as **Low**, **Medium** or **High**, shown colour-coded.

### 2. Fetal Health Prediction
Enter 21 measurements from a CTG report (such as baseline heart rate, accelerations and uterine contractions) and the model classifies the baby's health as **Normal**, **Suspect** or **Pathological**.

---

## Model Performance

| Model | Dataset | Algorithm | Result |
|---|---|---|---|
| Pregnancy risk | 1,014 patient records, 3 classes | Gradient Boosting | **84.2%** test accuracy |
| Fetal health | 2,126 CTG records, 21 features, 3 classes | Gradient Boosting | **93%** accuracy, **0.97** AUC |

**How the pregnancy risk model was built:**
- Removed impossible records (heart rate of 7) and dropped Systolic BP, which strongly overlapped with Diastolic BP (VIF ≈ 80).
- Scaled the features and used a stratified 80/20 train-test split.
- Compared Logistic Regression, KNN, Random Forest and Gradient Boosting, tuned with GridSearchCV.
- Gradient Boosting performed best and caught about 96% of high-risk cases in the test set.

Full training steps are in the [`notebook/`](./notebook) folder.

---

## Tech Stack

- **Language:** Python
- **Machine learning:** Scikit-learn, NumPy, Pandas
- **Web app:** Streamlit, streamlit-option-menu
- **Visualisation:** Plotly

---

## Project Structure

```
├── main.py          # Streamlit app (all pages)
├── codebase/        # Helper code used by the app
├── model/
│   ├── finalized_maternal_model.sav   # Pregnancy risk model
│   ├── scaler_maternal_model.sav      # Scaler for pregnancy risk inputs
│   └── fetal_health_classifier.sav    # Fetal health model
├── notebook/
│   ├── maternal-predicting-pregnancy-risk-levels.ipynb
│   └── fetal-health-classifier.ipynb
├── graphics/        # Screenshots and EDA charts
└── requirements.txt
```

---

## Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/Vanshikaaa28/MedPredict.git
cd MedPredict
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Start the app**
```bash
streamlit run main.py
```

Then open the local address shown in the terminal (usually http://localhost:8501).

---

## Datasets

- **[Maternal Health Risk](https://www.kaggle.com/datasets/csafrit2/maternal-health-risk-data)** dataset (Kaggle): 1,014 records with age, blood pressure, blood sugar, body temperature, heart rate and risk level.
- **[Fetal Health Classification](https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification)** dataset (Kaggle): 2,126 CTG records labelled Normal, Suspect or Pathological.

---

## Limitations & Future Work

- The datasets are small, so the models may not generalise to every hospital.
- Planned improvements: train on larger real-world data, explain each prediction, and validate user inputs.

---

## Team

Built as an institute group project.
- **Vanshika Jaiswal** – Pregnancy risk model, Dashboard
- **Anushka Kesarwani** - Fetal health model

---

## License

This project is licensed under the [GNU GPL v3.0](./LICENSE).
