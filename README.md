# Airline Ticket Price Prediction Using Machine Learning

A full-stack Django web application that predicts airline ticket prices based on flight route, airline, stops, departure/arrival timing, and travel class using a trained Random Forest regression model.

---

## Features

- **User Portal (`userapp`):** Register, log in, input flight search parameters, and get instant predicted ticket fares.
- **Admin Dashboard (`adminapp`):** Manage datasets, upload flight records, run/evaluate machine learning models, and view accuracy metrics.
- **Pre-Trained ML Model:** Includes serialized Random Forest model artifacts (`airline_rf.pkl`) ready for immediate inference without retraining from scratch.
- **MySQL Integration:** Pre-configured relational database schema (`flightproject.sql`) for user accounts, datasets, and prediction logs.

---

## Tech Stack

- **Backend:** Python, Django
- **Machine Learning & Data:** Scikit-learn (Random Forest Regressor), Pandas, NumPy
- **Database:** MySQL (via XAMPP / phpMyAdmin)
- **Frontend:** HTML5, CSS3, Bootstrap, JavaScript

---

## Project Structure

```text
flightproject/
├── adminapp/            # Admin dashboard, dataset upload, and model evaluation views
├── mainapp/             # Landing pages, authentication, and core routing
├── userapp/             # User dashboard and flight fare prediction interface
├── flightproject/       # Main Django project configuration (settings.py, urls.py)
├── DATASET/             # Flight fare CSV datasets
├── assets/              # Static CSS, JS, and UI assets
├── media/               # User/dataset uploaded files
├── airline_rf.pkl       # Trained Random Forest regression model
├── flightproject.sql    # MySQL database dump
├── manage.py            # Django CLI entry point
└── requirements.txt     # Python dependencies
---
```
## Screenshots

### Home Page
![Home Page](screenshots/home.png)

### Flight Price Prediction
![Flight Price Prediction](screenshots/prediction.png)

### Algorithm Comparison
![Algorithm Comparison](screenshots/comparison.png)

### Login Page
![Login Page](screenshots/login.png)


