## End to End MAchine Learning Project
# Student Performance Prediction

A machine learning project that predicts student math scores based on various demographic and academic factors using multiple regression algorithms.

## Overview

This project implements an end-to-end machine learning pipeline to predict student performance in mathematics. The system evaluates multiple regression models and automatically selects the best performer for deployment through a Flask web application.

## Features

- **Automated Model Selection**: Tests 7 different regression algorithms with hyperparameter tuning
- **Complete ML Pipeline**: Data ingestion, transformation, model training, and prediction
- **Web Interface**: Flask-based UI for making predictions
- **Custom Error Handling**: Comprehensive logging and exception tracking
- **Preprocessing Pipeline**: Handles both numerical and categorical features

## Project Structure

```
mlproject/
├── src/
│   ├── components/
│   │   ├── data_ingestion.py       # Loads and splits data
│   │   ├── data_transformation.py  # Feature engineering & preprocessing
│   │   └── model_trainer.py        # Model training & evaluation
│   ├── pipeline/
│   │   └── predict_pipeline.py     # Prediction pipeline for new data
│   ├── exception.py                # Custom exception handling
│   ├── logger.py                   # Logging configuration
│   └── utils.py                    # Utility functions
├── artifacts/                      # Stores trained models & data
├── notebook/                       # Jupyter notebooks for exploration
├── templates/                      # HTML templates for Flask app
├── app.py                         # Flask application
├── setup.py                       # Package setup
└── requirements.txt               # Project dependencies
```

## Models Evaluated

The system tests and compares the following algorithms:

- Random Forest Regressor
- Decision Tree Regressor
- Gradient Boosting Regressor
- Linear Regression
- XGBoost Regressor
- CatBoost Regressor
- AdaBoost Regressor

Each model undergoes GridSearchCV with 3-fold cross-validation to find optimal hyperparameters.

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd mlproject
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Training the Model

Run the complete pipeline (data ingestion, transformation, and training):

```bash
python src/components/data_ingestion.py
```

This will:
- Load the dataset from `notebook/data/stud.csv`
- Split data into train/test sets (80/20)
- Apply preprocessing transformations
- Train and evaluate all models
- Save the best model to `artifacts/model.pkl`

### Running the Web Application

Start the Flask server:

```bash
python app.py
```

Navigate to `http://localhost:5000` in your browser to access the prediction interface.

### Making Predictions

The web interface accepts the following inputs:

- **Gender**: Male/Female
- **Race/Ethnicity**: Group A/B/C/D/E
- **Parental Level of Education**: High school, some college, bachelor's, master's, etc.
- **Lunch**: Standard or free/reduced
- **Test Preparation Course**: Completed or none
- **Reading Score**: 0-100
- **Writing Score**: 0-100

The model will predict the expected math score based on these features.

## Data Pipeline

### 1. Data Ingestion
- Reads raw student data
- Splits into training and testing sets
- Saves processed data to artifacts folder

### 2. Data Transformation
- **Numerical Features**: `writing_score`, `reading_score`
  - Median imputation for missing values
  - Standard scaling
- **Categorical Features**: `gender`, `race_ethnicity`, `parental_level_of_education`, `lunch`, `test_preparation_course`
  - Most frequent imputation
  - One-hot encoding
  - Standard scaling (with_mean=False)

### 3. Model Training
- Trains multiple regression models with hyperparameter tuning
- Selects best model based on R² score
- Saves trained model and preprocessor for predictions

## Performance Metrics

The system uses R² score as the primary evaluation metric. Models scoring below 0.6 are rejected to ensure prediction quality.

## Logging

All operations are logged with timestamps to the `logs/` directory. Log files include:
- Component execution details
- Error messages with line numbers
- Model performance metrics

## Error Handling

Custom exception handling provides detailed error messages including:
- File name where error occurred
- Line number
- Error description

## Dependencies

Key libraries used:
- **pandas** & **numpy**: Data manipulation
- **scikit-learn**: ML algorithms and preprocessing
- **xgboost** & **catboost**: Gradient boosting implementations
- **Flask**: Web application framework

See `requirements.txt` for complete list.
