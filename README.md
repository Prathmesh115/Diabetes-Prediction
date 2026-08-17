# Diabetes-Prediction


This project is an end-to-end Machine Learning application that predicts
whether a person is likely to have diabetes based on medical inputs.

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-Learn (MinMaxScaler, Logistic Regression)
- FastAPI
- Streamlit
- Postman

## Features
- ML model training and saving
- REST API using FastAPI
- Frontend UI using Streamlit
- API testing using Postman

## How to Run
1. Install dependencies
   python -m pip install -r requirements.txt

2. Train model
   python train_model.py

3. Run backend
   python -m uvicorn app:app --reload

4. Run frontend
   python -m streamlit run front_end.py

5.
