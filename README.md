# ⚡ Power Consumption Detection & Prediction

An intelligent machine learning and deep learning project focused on analysing, predicting, and optimizing household electrical power consumption. The project combines an interactive Streamlit application with time-series forecasting models and hyperparameter optimization techniques to explore accurate and efficient energy consumption prediction.

## 📌 Overview

Monitoring and forecasting electricity consumption play an important role in energy management, resource optimization, and identifying consumption patterns.

This project explores machine learning and deep learning approaches to predict household power consumption using electrical parameters and historical consumption data.

It includes an interactive prediction application powered by a trained Random Forest Regressor, along with Jupyter Notebook implementations of recurrent neural network architectures and optimization algorithms for model development and performance improvement.

## ✨ Key Features

- Interactive power consumption prediction dashboard built with Streamlit.
- Machine learning-based prediction using Random Forest Regressor.
- Time-series forecasting using RNN, LSTM, and GRU architectures.
- Hyperparameter optimization using Optuna.
- Exploration of nature-inspired optimization techniques, including Particle Swarm Optimization (PSO) and Ant Colony Optimization (ACO).
- Data preprocessing, normalization, and time-series sequence generation.
- Model evaluation using multiple regression performance metrics.
- Visualization and analysis of prediction results.

## 🧠 Model Development & Optimization

The project explores multiple approaches to power consumption prediction.

### 1. Machine Learning

**Random Forest Regressor**

A supervised machine learning algorithm used in the Streamlit application to estimate power consumption based on user-provided electrical parameters.

### 2. Deep Learning – Time-Series Forecasting

The project explores recurrent neural network architectures to capture patterns in historical electricity consumption data.

- **RNN (Recurrent Neural Network):** Learns sequential relationships in consumption data.
- **LSTM (Long Short-Term Memory):** Captures longer-term dependencies in time-series observations.
- **GRU (Gated Recurrent Unit):** Provides an alternative recurrent architecture for sequential prediction.

### 3. Hyperparameter Optimization

Different optimization approaches are explored to improve model configurations and investigate their impact on predictive performance.

- **Optuna:** Automated hyperparameter search and optimization.
- **PSO (Particle Swarm Optimization):** A population-based optimization approach inspired by collective behaviour.
- **ACO (Ant Colony Optimization):** A nature-inspired optimization technique based on the foraging behaviour of ants.

## 📊 Input Parameters

The prediction workflow uses electrical measurements and household energy consumption features, including:

| Parameter | Description |
|---|---|
| Voltage | Electrical voltage measurement |
| Global Intensity | Overall electrical current intensity |
| Sub Metering 1 | Energy consumption recorded by sub-meter 1 |
| Sub Metering 2 | Energy consumption recorded by sub-meter 2 |
| Sub Metering 3 | Energy consumption recorded by sub-meter 3 |

The target variable for the time-series forecasting experiments is **Global Active Power**.

## 📂 Project Structure

```text
Power_Consumption_Detection/
│
├── power.py
├── requirements.txt
├── random_forest_regressor_model.joblib
│
├── PARAMETER OPTIMIZATION.ipynb
├── POWER_CONSUMPTION_PREDICTION.ipynb
│
├── README.md
│
└── .devcontainer/
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Neural Networks | RNN, LSTM, GRU |
| Optimization | Optuna, PSO, ACO |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Web Application | Streamlit |
| Model Persistence | Joblib |

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Charchit-Gharai/Power_Consumption_Detection.git

cd Power_Consumption_Detection
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

For running the deep learning and optimization notebooks, ensure the required notebook-specific libraries are installed, including TensorFlow and Optuna.

## ▶️ Running the Streamlit Application

Execute the following command:

```bash
streamlit run power.py
```

Open the local URL displayed in your terminal, typically:

```text
http://localhost:8501
```

Enter the required electrical measurements and generate a power consumption prediction through the interactive dashboard.

## 📓 Jupyter Notebooks

The repository includes two notebooks covering model development and optimization.

**1. POWER_CONSUMPTION_PREDICTION.ipynb**

Focuses on developing and evaluating deep learning models for household electricity consumption forecasting using recurrent neural network architectures, including RNN, LSTM, and GRU.

**2. PARAMETER OPTIMIZATION.ipynb**

Explores hyperparameter optimization and model configuration strategies using Optuna and nature-inspired optimization approaches such as PSO and ACO.

## 📈 Model Evaluation

Model performance is examined using standard regression evaluation metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Root Mean Squared Error (RMSE):** Measures prediction error on the original target scale.
- **R² Score:** Evaluates how well the model explains the variation in the target variable.

These metrics help assess and compare predictive performance across different modelling approaches.

## 🎯 Project Objectives

- Develop predictive models for household electricity consumption.
- Explore machine learning and deep learning approaches for energy forecasting.
- Investigate the effectiveness of different recurrent neural network architectures.
- Experiment with hyperparameter optimization and nature-inspired algorithms.
- Build an interactive application to demonstrate machine learning-based power consumption prediction.
- Explore approaches that can contribute to more informed energy monitoring and management.

## 📝 Notes

- This project is intended for demonstration and educational use.
- Model predictions are based on the trained dataset used during development and may require recalibration for production-grade deployment.
- For real-world industrial use, data quality validation and retraining with domain-specific data are recommended.


*Exploring intelligent energy forecasting through machine learning, deep learning, and optimization.*
