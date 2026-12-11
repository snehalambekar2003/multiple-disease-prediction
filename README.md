# HealthPredict—Multiple Disease Prediction System

HealthPredict is a machine learning-based web application designed to predict the likelihood of five diseases using patient-provided input features. The project combines data preprocessing, machine learning models, and a Flask web application to demonstrate how predictive analytics can support healthcare-related insights.

> **Disclaimer:** This project is developed for educational and demonstration purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.

## Diseases Covered

- Diabetes
- Heart Disease
- Parkinson's Disease
- Breast Cancer
- Chronic Kidney Disease

## Features

- Five individual disease prediction modules.
- Machine learning models trained using disease-specific datasets.
- Data preprocessing and feature scaling.
- Flask-based web interface.
- Prediction results displayed through web forms.
- SQLite database integration to store prediction history.
- Modular project structure for adding more disease prediction modules.

## Technologies Used

| Category                | Technologies        |
| ----------------------- | ------------------- |
| Programming Language    | Python              |
| Data Analysis           | Pandas, NumPy       |
| Data Visualization      | Matplotlib, Seaborn |
| Machine Learning        | Scikit-learn        |
| Web Framework           | Flask               |
| Database                | SQLite              |
| Development Environment | Jupyter Notebook    |
| Version Control         | Git and GitHub      |

## Project Structure

```text
Multiple_Disease_Prediction/
│
├── data/
│   ├── diabetes.csv
│   ├── heart_disease/
│   │   └── processed.cleveland.data
│   ├── parkinsons.csv
│   ├── breast_cancer/
│   │   └── (Scikit-learn dataset; loaded through Python)
│   └── kidney_disease.csv
│
├── notebooks/
│   ├── 01_diabetes_prediction.ipynb
│   ├── 02_heart_disease_prediction.ipynb
│   ├── 03_parkinsons_prediction.ipynb
│   ├── 04_breast_cancer_prediction.ipynb
│   └── 05_kidney_disease_prediction.ipynb
│
├── src/
│
├── models/
│   ├── diabetes_model.pkl
│   ├── heart_disease_model.pkl
│   ├── parkinsons_model.pkl
│   ├── breast_cancer_model.pkl
│   └── kidney_disease_model.pkl
│
├── app/
│   ├── flask_app.ipynb
│   └── templates/
│
├── README.md
└── .gitignore
```

*Note: The structure above describes the main project components. Some folders may contain additional files.*

## Machine Learning Models

The project explores and compares multiple machine learning algorithms, including:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest

Model selection and evaluation are performed separately for each disease module.

### Model Evaluation

The models are evaluated using classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Performance varies by dataset and test split. Results should not be interpreted as evidence of clinical accuracy or real-world medical effectiveness.

## Database Integration

HealthPredict uses SQLite to maintain a prediction history.

The `prediction_history` table stores:

- Prediction ID
- Disease name
- Prediction result
- Prediction date and time

The database records prediction outcomes without storing the submitted patient feature values.

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Multiple_Disease_Prediction
```

### 2. Create and activate a Conda environment

```bash
conda create -n disease_prediction python=3.11
conda activate disease_prediction
```

### 3. Install required packages

```bash
pip install pandas numpy matplotlib seaborn scikit-learn flask joblib
```

### 4. Open the project

Open the project in Jupyter Notebook.

### 5. Start the Flask application

Open `app/flask_app.ipynb` and run its cells in the required order to load the models and start the Flask development server.

### 6. Open the application

Visit the local URL displayed by Flask in your browser.

## Future Improvements

- Add more disease prediction modules.
- Develop a prediction history dashboard.
- Improve the user interface and user experience.
- Add stronger validation and testing.
- Evaluate models on independent external datasets.

## Author

**Snehal Ambekar**

---

If you find this project useful, feel free to explore the repository and share your feedback.
