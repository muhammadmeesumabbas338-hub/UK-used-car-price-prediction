# UK-used-car-price-prediction
AutoValue: UK Used Car Price Prediction

AutoValue is an end-to-end machine learning application that estimates the selling price of a used car. It is trained on 97,709 cleaned UK listings from nine brands, dated up to 2020, with prices converted to US dollars.

The project covers data cleaning, exploratory analysis, outlier handling and feature engineering. Four regression models were compared: Ridge Regression, Decision Tree, Random Forest and Gradient Boosting. The tuned Random Forest performed best, with an R² of 0.958 and a mean absolute error of about $1,498 on the test data.

The Streamlit app lets users enter a car's details and get an estimated price. It also has pages for market data and model performance.

Tools: Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Streamlit and Joblib.

Limitation: Estimates reflect the UK market up to 2020, not current prices.
