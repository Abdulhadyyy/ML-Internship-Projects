# Car Price Prediction with Machine Learning

Predicts used car selling prices using regression models.

## Dataset
301 records | Features: Present Price, KMs Driven, Fuel Type, Seller Type, Transmission, Owner, Car Age

## Models & Results
| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | 1.2219 | 1.8792 | 0.8467 |
| Random Forest | 0.6389 | 0.9686 | 0.9593 |
| Gradient Boosting | 0.5556 | 0.8907 | 0.9656 |

✅ Best Model: Gradient Boosting (R² = 0.9656)

## Tech Stack
Python, Pandas, Scikit-learn, Matplotlib, Seaborn

## How to Run
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook car_price_prediction.ipynb