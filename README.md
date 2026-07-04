# PM2.5 Prediction using Baseline, LSTM and GRU

## Project Description

This project aims to predict PM2.5 concentration using deep learning models. Three different approaches are implemented and compared:

* Naive Persistence (Baseline)
* Long Short-Term Memory (LSTM)
* Gated Recurrent Unit (GRU)

The models are evaluated using several regression metrics including MAE, RMSE, MAPE and R² Score.

---

# Dataset

The dataset used in this project is the **Beijing PM2.5 Dataset** obtained from the UCI Machine Learning Repository.

The dataset contains hourly air quality measurements together with meteorological variables such as:

* PM2.5 concentration
* Temperature
* Pressure
* Dew Point
* Wind Direction
* Wind Speed
* Snow
* Rain

Dataset source:

https://archive.ics.uci.edu/

---

# Project Structure

```
Project/
│
├── data/
│   └── PRSA_data.csv
│
├── notebook/
│   └── Preprocess_Baseline_GRU_LSTM.ipynb
│
├── models/
│   ├── lstm_model.keras
│   └── gru_model.keras
│
├── figures/
│   ├── mse.png
│   ├── rmse.png
│   ├── residual.png
│   └── actual_vs_predicted.png
│
├── Report.pdf
│
├── README.md
│
└── requirements.txt
```

---

# Required Libraries

The project is implemented using Python 3.10 (or newer).

Required packages:

* numpy
* pandas
* matplotlib
* scikit-learn
* tensorflow
* keras
* jupyter

Install all dependencies using

```bash
pip install -r requirements.txt
```

or

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
```

---

# How to Run

1. Clone or download the project.

2. Install the required libraries.

3. Place the dataset inside the **data** folder.

4. Open

```
Preprocess_Baseline_GRU_LSTM.ipynb
```

using Jupyter Notebook or Visual Studio Code.

5. Run the notebook cells sequentially.

The notebook performs the following steps:

* Data preprocessing
* Missing value handling
* Feature scaling
* Sequence generation
* Baseline prediction
* LSTM training
* GRU training
* Model evaluation
* Visualization of results

---

# Evaluation Metrics

The following evaluation metrics are used:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* Mean Absolute Percentage Error (MAPE)
* Coefficient of Determination (R² Score)

---

# Output

After execution, the notebook generates:

* Performance comparison table
* MSE comparison chart
* RMSE comparison chart
* R² comparison chart
* Actual vs Predicted plot
* Residual plot

---

# Author

Esmaeil Aliakbari

Artificial Intelligence Course Project
