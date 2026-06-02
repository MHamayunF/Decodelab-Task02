# Iris Flower Classification using K-Nearest Neighbors (KNN)

A production-ready Flask app for classifying Iris flowers using a K-Nearest Neighbors (KNN) model built with Scikit-learn.

## Project Structure

```
iris_flask_project/
│
├── app.py               ← Flask server (routes, prediction logic)
├── train_model.py       ← Train KNN model & save model artifacts
├── requirements.txt     ← Python dependencies
│
├── model/               ← Auto-created by train_model.py
│   ├── iris_knn_model.pkl
│   ├── scaler.pkl
│   └── encoder.pkl
│
└── templates/
    └── index.html       ← Full UI (prediction form)
```

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Download the Iris Dataset

Download `Iris.csv` from Kaggle:

https://www.kaggle.com/datasets/uciml/iris

Place `Iris.csv` in the root of the project folder.

### 3. Train the Model

```bash
python train_model.py
```

This will:

- Train the KNN classifier
- Print test accuracy and classification report
- Save model files to the `model/` folder

### 4. Run the Flask App

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

in your browser.

---

## KNN Model Details

```
Algorithm: K-Nearest Neighbors (KNN)

Input Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Preprocessing:
- StandardScaler for feature scaling

Model Parameters:
- n_neighbors = 5
- metric = 'minkowski'
- p = 2 (Euclidean Distance)
```

### Working Principle

1. The input flower measurements are scaled using StandardScaler.
2. The KNN model finds the 5 nearest training samples.
3. The flower is assigned the class that appears most frequently among its nearest neighbors.
4. The prediction and confidence score are returned to the user.

---

## API Endpoints

| Endpoint   | Method | Description                       |
| ---------- | ------ | --------------------------------- |
| `/`        | GET    | Main UI                           |
| `/predict` | POST   | JSON input → species prediction   |

### POST /predict — Example

#### Request

```json
{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}
```

#### Response

```json
{
  "success": true,
  "species": "Iris-setosa",
  "confidence": 98.75
}
```

---

## Classes

| Class | Encoding |
|---------|----------|
| Iris-setosa | 0 |
| Iris-versicolor | 1 |
| Iris-virginica | 2 |

---

## Technologies Used

- Python
- Flask
- Scikit-learn
- NumPy
- Pandas
- Joblib
- HTML/CSS

---

## Model Performance

The KNN classifier is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

These metrics help measure the model's performance on unseen test data.

---

## Author

Developed as a Machine Learning and Flask deployment project for Iris Flower Classification using the K-Nearest Neighbors (KNN) algorithm.
