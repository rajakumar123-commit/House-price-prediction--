🏠 House Price Prediction System

Production-Style Machine Learning Inference Web Application

This repository contains an end-to-end Machine Learning inference system that predicts California house prices using a trained regression pipeline served through a Flask web application.

The project demonstrates how a Machine Learning model moves from offline training to online inference, following industry-standard ML engineering practices.

📌 Problem Statement

Accurately estimating house prices requires combining geographical, demographic, and housing-related attributes.
This project solves the problem by training a regression model on historical housing data and deploying it as a real-time prediction service.

The emphasis is not only on model accuracy, but also on:

reproducibility

maintainability

deployability

🧠 Machine Learning Overview
Dataset

California Housing Prices Dataset

Target variable: median_house_value

Input Features (Complete List)

The system expects exactly 9 input features, which match the training schema.
| Feature              | Type   | Description                 |
| -------------------- | ------ | --------------------------- |
| `longitude`          | float  | Longitude coordinate        |
| `latitude`           | float  | Latitude coordinate         |
| `housing_median_age` | float  | Median age of houses        |
| `total_rooms`        | float  | Total rooms in the block    |
| `total_bedrooms`     | float  | Total bedrooms in the block |
| `population`         | float  | Population of the block     |
| `households`         | float  | Number of households        |
| `median_income`      | float  | Median income (×10,000 USD) |
| `ocean_proximity`    | string | Proximity to ocean          |

Accepted ocean_proximity Values

INLAND

<1H OCEAN

NEAR OCEAN

NEAR BAY

ISLAND

🔧 Preprocessing & Pipeline Design

A Scikit-learn Pipeline with ColumnTransformer is used to guarantee consistency between training and inference.

Numerical features

Median imputation

Standard scaling

Categorical feature

Mode imputation

One-hot encoding

Why a Pipeline?

Prevents data leakage

Ensures identical preprocessing in production

Allows the entire workflow to be deployed as a single artifact

🤖 Model Selection

Multiple regression models were evaluated using k-fold cross-validation, including:

Linear Regression

Ridge / Lasso

Random Forest

HistGradientBoostingRegressor (final choice)

The final model was tuned using GridSearchCV with RMSE as the primary metric.

📦 Model Artifact (model.pkl)

The trained preprocessing pipeline and regression model are serialized into:
model.pkl


This file:

Contains preprocessing + model logic

Is loaded once at application startup

Is reused for all prediction requests

Training happens offline.
Production only performs inference.


🏗️ System Architecture

User (Browser)
      ↓
Frontend (HTML / CSS / JS)
      ↓
Flask Backend (main.py)
      ↓
ML Pipeline (model.pkl)
      ↓
Prediction Response
      ↓
UI displays result

This architecture reflects a lightweight ML inference service, similar to real-world deployments.

🔄 Request Flow

User submits housing details via the web UI

Browser sends a POST request to Flask

Flask validates and structures input

ML pipeline performs preprocessing + prediction

Predicted house price is returned

UI renders the result instantly

📂 Project Structure

house-price-prediction/
│
├── main.py                # Flask inference service
├── model.pkl              # Trained ML pipeline
├── requirements.txt       # Dependency specification
├── README.md              # Documentation
│
├── templates/
│   └── index.html         # Frontend UI
│
└── static/
    ├── css/
    │   └── style.css
    └── images/
        └── bg.png

▶️ Running the Application Locally

pip install -r requirements.txt
python main.py

Open in browser:
http://127.0.0.1:5000

🧪 Example Prediction
Longitude: -122.23
Latitude: 37.88
Median Income: 8.3
Ocean Proximity: NEAR BAY

Output
Predicted House Price ≈ $460,897

🚀 Deployment Philosophy

Model training is performed offline

Only inference logic runs in production

Model is loaded once and reused

Dependencies are controlled via requirements.txt

This design is scalable, efficient, and production-ready.

🛠️ Technology Stack

Python

Flask

Scikit-learn

Pandas / NumPy

HTML / CSS / JavaScript

Git & GitHub

🎯 Key Engineering Takeaways

End-to-end ML workflow

Proper separation of training and inference

Pipeline-based preprocessing

Clean project structure

Industry-aligned deployment practices

👤 Author

Raja
B.Tech – Computer Science
Aspiring Software / Machine Learning Engineer

⭐ Final Note

This project is designed to demonstrate how Machine Learning systems are built, packaged, and served in real-world applications, not just how models are trained.

A good ML model is useful only when it can be reliably deployed and maintained.
