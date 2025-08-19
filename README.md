# 🏡 House Price Prediction Web App

A **Flask-based machine learning web application** that predicts house prices based on features like bedrooms, bathrooms, square footage, year built, etc.

---

# 🔖 Badges
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-2.0-green)
![scikit--learn](https://img.shields.io/badge/scikit--learn-1.5-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Handling-yellowgreen)
![NumPy](https://img.shields.io/badge/NumPy-Math%20Library-lightgrey)

---

# 📂 Project Structure

HousePriceApp/
│
├── app.py # Flask web app
├── train_model.py # Script to train and save the model
├── house_price_model.pkl # Trained DecisionTreeRegressor model
├── House-Price.csv # Dataset used for training
├── requirements.txt # Python dependencies
├── templates/
│ └── index.html # Frontend HTML form
└── README.md # Project documentation

# ⚙️ Setup Instructions

1. Clone or Download the Project

git clone <your-repo-url>
cd HousePriceApp

2. Install Dependencies

pip install -r requirements.txt

3. Train the Model

python train_model.py

4. Start the Flask App

python app.py

Now open your browser at 👉 http://127.0.0.1:5000/

🎯 Usage
Enter house details (bedrooms, bathrooms, sqft, etc.) in the form.

Click Predict.

The model will return the estimated house price.

📊 Dataset
The dataset used is House-Price.csv which contains columns like:

bedrooms

bathrooms

sqft_living

sqft_lot

floors

waterfront

view

condition

sqft_above

sqft_basement

yr_built

yr_renovated

price (target variable)

💻 Tech Stack

Frontend: HTML (Jinja2 templating)

Backend: Flask (Python)

ML Model: DecisionTreeRegressor (scikit-learn)

Data Handling: Pandas, NumPy

👨‍💻 Author :

Tanay Pateria
Data Scientist

✨ Happy Coding!
