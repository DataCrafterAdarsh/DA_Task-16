# 📊 Task 16 – Sales Forecasting (Time Series Trend & Prediction)

## 👨‍💻 Internship
Data Analyst Internship  
Task 16: Forecasting – Time Series Trend & Prediction  

---

## 📁 Dataset
File Name: stores_sales_forecasting.csv  

Main Columns Used:
- Order Date
- Sales
- Quantity
- Profit

Target Variable:
- Sales

---

## 🎯 Objective
To analyze historical sales data and predict future sales using time series forecasting techniques.

---

## 🛠 Tools & Libraries Used

Language:
- Python (Jupyter Notebook / Colab)

Libraries:
- pandas
- matplotlib
- statsmodels
- numpy
- sklearn

---

## 🔍 Steps Performed

1. Loaded the dataset using pandas.
2. Converted "Order Date" into datetime format.
3. Aggregated sales monthly using groupby.
4. Plotted sales trend over time.
5. Applied rolling mean to check seasonality.
6. Split data into train and test sets (time-based split).
7. Applied Exponential Smoothing model.
8. Generated sales forecast.
9. Calculated MAE and MAPE for evaluation.
10. Exported forecast results to CSV.

---

## 📈 Model Used

Exponential Smoothing (Additive Trend)

Reason:
Suitable for time series data with trend patterns.

---

## 📊 Evaluation Metrics

- MAE (Mean Absolute Error): ______
- MAPE (Mean Absolute Percentage Error): ______ %

Lower values indicate better prediction accuracy.

---

## 📤 Output Files

- task16_forecasting.ipynb
- forecast_output.csv
- forecast_report.txt

---

## 💡 Key Learnings

- Understood time-based train/test splitting.
- Learned how to detect trend and seasonality.
- Applied time series forecasting model.
- Evaluated model performance using MAE and MAPE.
- Gained practical understanding of business sales prediction.

---

## 🚀 Conclusion

Time series forecasting helps businesses predict demand and plan inventory.  
The implemented model provides reasonable future sales estimates based on historical trends.

