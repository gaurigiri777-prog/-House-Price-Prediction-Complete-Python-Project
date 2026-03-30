# 🏡 California Housing Price Prediction (Linear Regression)

Predicting **median house value** using the famous **California Housing Dataset** with a complete end-to-end Machine Learning pipeline built in Python & Scikit-Learn.

---

## 🔥 Project Highlights

- ✔ Real-world dataset (California Census Data)
- ✔ Complete EDA (plots, correlations, distributions)
- ✔ Data cleaning & handling missing values
- ✔ Categorical encoding (`ocean_proximity`)
- ✔ Linear Regression Model
- ✔ Model Evaluation (MAE, MSE, RMSE, R²-score)
- ✔ Predict new house prices with trained model
- ✔ Clean, readable Jupyter Notebook

---

## 📂 Project Structure

```
California-Housing-Price-Prediction/
│── README.md
│── California_Housing_LR.ipynb
│
│── data/
│     └── california_housing.csv
│
│── images/
│     ├── distribution_price.png
│     ├── heatmap.png
│     ├── scatter_lat_lon.png
│     ├── actual_vs_predicted.png
│
│── models/
│     └── linear_regression_model.pkl
│
│── notebook/
│     └── EDA_plots.ipynb
```

---

## 📊 Exploratory Data Analysis (EDA)

### 🔹 House Value Distribution  
<img width="906" height="479" alt="Distribution of house price" src="https://github.com/user-attachments/assets/d4b6aecb-77b6-4fd0-b2c9-b5dd960609a6" />


### 🔹 Output Metrices  
<img width="230" height="82" alt="output metrices" src="https://github.com/user-attachments/assets/a287eb47-745d-41f3-b6a1-fc2eb5024e30" />

### 🔹 House price Output 
<img width="200" height="41" alt="Output Value" src="https://github.com/user-attachments/assets/b72a4179-4a8f-4efc-8e1d-95e20b83e7c1" />

---

## 🛠 Tech Stack

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Scikit-Learn**
- **Jupyter Notebook**

---

## 📘 Model Overview

We used **Linear Regression** because:

- Simple & interpretable  
- Good baseline for continuous prediction  
- Fast and effective for this dataset  

**Evaluation Metrics:**

| Metric | Description |
|--------|-------------|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Model Accuracy |

---

## 🧪 Predicting New House Prices

```python
new_house = {
    "longitude": -122.23,
    "latitude": 37.88,
    "housing_median_age": 25,
    "total_rooms": 2000,
    "total_bedrooms": 400,
    "population": 850,
    "households": 340,
    "median_income": 5.5,
    "ocean_proximity_INLAND": 0,
    "ocean_proximity_ISLAND": 0,
    "ocean_proximity_NEAR BAY": 1,
    "ocean_proximity_NEAR OCEAN": 0
}

new_df = pd.DataFrame([new_house]).reindex(columns=X.columns, fill_value=0)

predicted_value = model.predict(new_df)
print("Predicted Median House Value:", predicted_value[0])
```

---

## 🏁 Results

- The model achieved an **R² score of ~0.64 – 0.73** (expected range)
- Error metrics are well within the typical California Housing baseline
- Good starting point for further improvement (RandomForest, XGBoost, etc.)

---

## 📌 Future Enhancements

- 🔹 Train advanced models (Random Forest, XGBoost)
- 🔹 Feature engineering (rooms_per_household, bedrooms_ratio, etc.)
- 🔹 Hyperparameter tuning
- 🔹 Deploy model using Flask / FastAPI
- 🔹 Add interactive dashboard using Streamlit

---

## 🤝 Contributing

Pull requests are welcome.  
If you'd like to improve visualizations or add a new model, feel free to submit a PR.

---

## ⭐ Acknowledgements

Dataset Source: *California Housing Dataset* (Census Data via Scikit-Learn)

---

## 🙋‍♂️ Author

**Gauri Giri**  
🚀 Data Analyst / ML Engineer  
📧 gaurigiri777@gmail.com 
🔗 Portfolio - https://cheerful-gnome-84f6ae.netlify.app
   LinkedIn - www.linkedin.com/in/gauri-giri-47865582


---

If you like this project, please ⭐ the repo!
