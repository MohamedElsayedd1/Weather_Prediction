
# 🌦️ Weather Prediction Using RNN (Seattle Weather Dataset)

This project predicts **future maximum temperature (temp_max)** using a **Recurrent Neural Network (RNN)** with multiple LSTM layers.
It uses the **Seattle Weather dataset (1462 samples)** and performs **time-series forecasting** based on historical weather data.

---

## 📂 Dataset

**Source:** Seattle Weather Dataset
**Total samples:** 1462

### **Columns used**

* `precipitation`
* `temp_max`
* `temp_min`
* `wind`

### **Target weather conditions (original categories)**

* drizzle
* rain
* sun
* snow
* fog

> In this version of the project, we specifically **predict `temp_max`** using RNN, based on previous time steps.

---

## 🎯 Project Objective

Build an **RNN-based time-series model** to predict the next day’s maximum temperature using the previous **10 days (window size = 10)**.

---

## 🧠 Model Architecture

The model is implemented in a **Jupyter Notebook** and built using **Keras/TensorFlow**.

### **Layers**

* 4 × LSTM layers with 50 units each
* Dropout (0.2) after each LSTM layer
* Dense output layer (1 neuron)
* Loss: **Mean Squared Error**
* Optimizer: **Adam**
* Epochs: **100**
* Batch size: **32**

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* TensorFlow + Keras
* Jupyter Notebook

---

## 📘 Notebook Structure

```
weather-prediction/
│── seattle-weather.csv
│── weather-prediction-rnn.ipynb
│── README.md
```

---

## 🔄 Data Preparation

* Missing & duplicated values checked
* Extracted training target: **temp_max**
* Converted dataset to supervised-learning format using sliding window:

```python
def df_to_XY(df, window_size=10):
    X_train = []
    y_train = []

    for i in range(10, len(training_set)):
        X_train.append(training_set[i-10:i, 0])
        y_train.append(training_set[i, 0])

    return np.array(X_train), np.array(y_train)
```

* Train/validation/test split:

  * **Train:** 0–800
  * **Validation:** 800–1000
  * **Test:** 1000–end

* Reshaped X → (samples, time_steps=10, features=1)

---

## 🏗️ Model Training

Training:

```python
history = regressor.fit(
    X_train, y_train,
    validation_data=(X_val, y_val),
    epochs=100,
    batch_size=32
)
```

Logged:

* training loss
* validation loss

Plotted curves for evaluation.

---

## 📊 Results & Visualization

### **1. Loss / Validation Loss Curve**

The notebook plots:

* Training loss
* Validation loss

This helps visualize convergence.

---

### **2. Temperature Prediction Plots**

The notebook generates:

* **Validation prediction vs actual values**
* **Test prediction vs actual values**

Using:

```python
train_pred = regressor.predict(X_train).flatten()
val_pred = regressor.predict(X_val).flatten()
test_pred = regressor.predict(X_test).flatten()
```

Predictions are then combined and compared to real values.

---

## 🚀 Usage

Open the notebook:

```
weather-prediction-rnn.ipynb
```

Run all cells to:

1. Load the dataset
2. Prepare the training window
3. Train RNN model
4. Visualize predictions

---

## 📌 Future Improvements

* Add actual **classification model** for drizzle/rain/sun/fog/snow
* Use multivariate LSTM with all weather features
* Build a web UI using Flask or Streamlit
* Add hyperparameter tuning (Keras Tuner)
* Add error metrics (RMSE, MAPE)
* Deploy model as API

---

## 📜 License

MIT License

---

## 🤝 Contribution

| Name                                                  | Section   |
| ----------------------------------------------------- | --------- |
| **Mohamed El-Sayed El-Shahat Ma'rouf**                | Section 4 |
| **Mohamed Tarek Sayed Gharib**                        | Section 4 |
| **Mohamed Kheiry Hassan**                             | Section 4 |
| **Mohamed Mahmoud Mohamed Hamed Marzouk**             | Section 4 |
| **Mostafa Shaaban Saber El-Badry**                    | Section 5 |
| **Dalia Wael Lotfy Abdel Aaty**                       | Section 2 |
| **Essam Mahmoud Mansour Khalil Heshish**              | Section 3 |
| **Mahmoud Mohamed Mohamed El-Aziz Ahmed Sharbas**     | Section 4 |
| **Abdelrahman Youssef Abdelrahman Mohamed El-Daoudi** | Section 3 |
| **Sameh Nabil Abdel Latif Abdel Hamid**               | Section 3 |
| **Mohamed Ayman El-Khodary El-Sawy**                  | Section 4 |
| **Abdel Hamid El-Sayed Abdel Hamid El-Refaey**        | Section 3 |
| **Ali Mohamed Ali Ali Bakri**                         | Section 3 |
| **Mohamed Mahmoud Mahmoud El-Morsi**                  | Section 4 |

PRs are welcome!
If you'd like to add new models (GRU, CNN-LSTM), feel free to contribute.


---

