# Multiple Disease Prediction System

A machine-learning web application that brings multiple
disease-prediction modules together in one Flask interface. The project
currently includes **Diabetes Prediction** and **Heart Disease
Prediction** modules. It is an educational portfolio project.

> **Disclaimer:** This project is for educational and demonstration
> purposes only. It is not a medical device, does not provide a
> diagnosis, and must not be used to make medical decisions.

## Project Status

  Component                                Status
  ---------------------------------------- ------------------------
  Diabetes prediction model                Completed
  Heart disease prediction model           Completed
  Flask integration for both modules       Implemented and tested
  Browser-based forms and result pages     Implemented and tested
  SQL / MySQL database                     Not implemented
  Standalone Flask launch using `app.py`   Planned
  Public deployment                        Planned
  Additional disease modules               Planned

## Features

-   Common homepage linking to the available prediction modules.
-   Separate input forms for each implemented module.
-   Machine-learning predictions from submitted health parameters.
-   Class probability outputs on result pages.
-   Flask backend with HTML and CSS templates.

## Technologies

-   Python 3.11
-   Pandas and NumPy
-   Scikit-learn
-   Joblib
-   Flask
-   HTML and CSS
-   Conda and Jupyter Notebook

## Project Structure

``` text
Multiple_Disease_Prediction/
├── data/
│   ├── diabetes.csv
│   └── heart_disease/
│       └── processed.cleveland.data
├── notebooks/
│   ├── 01_diabetes_prediction.ipynb
│   └── 02_heart_disease_prediction.ipynb
├── src/
├── models/
│   ├── diabetes_model.pkl
│   ├── imputer.pkl
│   ├── scaler.pkl
│   └── heart_disease_model.pkl
└── app/
    ├── flask_app.ipynb
    └── templates/
        ├── index.html
        ├── diabetes.html
        ├── result.html
        ├── heart_disease.html
        └── heart_result.html
```

The Flask application is currently run from `app/flask_app.ipynb`. A
standalone `app.py` entry point has not yet been created.

## Implemented Modules

### 1. Diabetes Prediction

-   **Dataset:** Pima Indians Diabetes dataset.
-   **Dataset size:** 768 records, 8 input features, and 1 binary
    target.
-   **Final model:** Balanced Logistic Regression.
-   **Test accuracy:** 73.38%.
-   **Class 1 precision:** 60%.
-   **Class 1 recall:** 70%.
-   **Class 1 F1-score:** 65%.
-   **Saved artifacts:** `diabetes_model.pkl`, `imputer.pkl`, and
    `scaler.pkl`.

Development included data cleaning, exploratory data analysis,
preprocessing, model comparison, cross-validation, and final evaluation.

### 2. Heart Disease Prediction

-   **Dataset:** UCI Heart Disease -- Cleveland
    (`processed.cleveland.data`).
-   **Dataset size:** 303 records and 13 input features.
-   **Target:** Original target values converted to binary classes: 0
    remains Class 0; values greater than 0 become Class 1.
-   **Final model:** Improved, tuned K-Nearest Neighbors (KNN) pipeline.
-   **Test accuracy:** 90.16%.
-   **Class 1 precision:** 87%.
-   **Class 1 recall:** 93%.
-   **Class 1 F1-score:** 90%.
-   **Mean cross-validation accuracy:** 82.63%.
-   **Saved model:** `heart_disease_model.pkl`.

The saved pipeline includes preprocessing and the KNN estimator. The
Flask route passes the 13 original input features to the pipeline for
transformation and prediction.

**Evaluation note:** The heart disease test set contains 61 records. Its
test performance should be interpreted cautiously and does not establish
clinical validity or guarantee performance on other populations.

## Model Development Workflow

1.  Load and inspect the dataset.
2.  Check missing values, duplicates, and data quality.
3.  Explore feature distributions and target classes.
4.  Prepare input features and target labels.
5.  Split data into training and testing sets.
6.  Build preprocessing and machine-learning pipelines.
7.  Train and compare classification algorithms.
8.  Apply cross-validation and hyperparameter tuning.
9.  Evaluate the selected model on the held-out test set.
10. Save the trained model or pipeline using Joblib.
11. Load the saved artifact into Flask.
12. Test the form-to-result workflow in a browser.

## Environment Setup

The project uses a Conda environment named `disease_prediction` with
Python 3.11.

``` bash
conda create -n disease_prediction python=3.11
conda activate disease_prediction
pip install pandas numpy matplotlib seaborn scikit-learn flask joblib jupyter
```

If needed, register the environment as a Jupyter kernel:

``` bash
python -m ipykernel install --user --name disease_prediction --display-name "Python (disease_prediction)"
```

## Run the Current Web Application

The application currently starts from the Jupyter Notebook:

1.  Open `app/flask_app.ipynb`.
2.  Select the `disease_prediction` kernel.
3.  Run the cells in order, including model loading, route definitions,
    and the Flask startup cell.
4.  When the Flask development server starts, open this address in
    Chrome or Microsoft Edge:

``` text
http://127.0.0.1:5000/
```

Keep the notebook kernel and Flask server running while using the local
website. This is a local address, not a public website URL.

## Future Enhancements

-   Add more disease-prediction modules using suitable datasets.
-   Integrate MySQL to store application records and prediction history,
    with appropriate privacy and security controls.
-   Move the Flask application into a standalone `app.py` file.
-   Improve input validation and error handling.
-   Test the application independently of Jupyter.
-   Deploy the application to a hosting platform for access through a
    public URL.

## Responsible Use

The models were developed using specific datasets and project-level
evaluation splits. Their outputs are machine-learning predictions, not
clinical assessments. Dataset size, data quality, population
differences, and model limitations can affect performance. Real-world
medical use would require external validation, calibration, bias
assessment, clinical review, and appropriate regulatory consideration.

## Project Note

This README describes work completed so far. Features marked as planned
or not implemented should not be considered completed functionality.
