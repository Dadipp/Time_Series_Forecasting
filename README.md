# ⏳ Time Series Forecasting

## 📌 Project Overview

Project ini berfokus pada **peramalan (forecasting) data deret waktu** menggunakan pendekatan statistik dan machine learning. Tujuan utama proyek adalah untuk memprediksi nilai di masa depan berdasarkan data historis menggunakan beberapa metode peramalan.

## 📈 Dataset

Dataset yang digunakan memuat data historis dengan format deret waktu (waktu vs nilai), contohnya:
- Penjualan harian/bulanan
- Permintaan produk
- Jumlah pengunjung
- Data sejenis lainnya

Fitur utama:
- Kolom waktu (timestamp/datetime)
- Kolom target (nilai yang akan diramalkan)

## 🔧 Metodologi

Proyek ini mencakup beberapa langkah penting:

1. **Exploratory Data Analysis (EDA)**
   - Visualisasi tren data historis
   - Deteksi musiman (seasonality) dan tren jangka panjang
   - Plot rolling mean & rolling std

2. **Data Preprocessing**
   - Parsing datetime
   - Handling missing values
   - Resampling (jika diperlukan)
   - Stationarity check (ADF Test)

3. **Modeling**
   Model-model yang digunakan meliputi:
   - **ARIMA / SARIMA**: model statistik klasik untuk data time series
   - **Prophet (opsional)**: model buatan Facebook untuk forecasting
   - **Machine Learning Model** seperti:
     - **Linear Regression**
     - **Random Forest Regressor**
     - **XGBoost Regressor**

4. **Evaluation**
   - Split data ke dalam **train/test set**
   - Evaluasi performa menggunakan metrik seperti:
     - MAE (Mean Absolute Error)
     - RMSE (Root Mean Squared Error)
     - MAPE (Mean Absolute Percentage Error)
   - Visualisasi hasil prediksi vs data aktual

## 📦 Libraries

- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `statsmodels` (untuk ARIMA)
- `sklearn` (untuk ML models)
- `xgboost` (untuk XGBoost Regressor)
- (Opsional) `prophet`, `pmdarima`

## 💡 Hasil & Insight

- Ditemukan pola tren dan musiman dalam data
- Beberapa model mampu memprediksi dengan akurasi tinggi (tergantung data dan parameter tuning)
- Performa model dievaluasi dan dibandingkan untuk memilih pendekatan terbaik
