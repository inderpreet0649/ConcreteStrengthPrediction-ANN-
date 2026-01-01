# 🏗️ Concrete Compressive Strength Prediction using Artificial Neural Network (ANN)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-ANN-green)
![Regression](https://img.shields.io/badge/Problem-Regression-purple)

---

## 📌 Project Overview

This project focuses on predicting the **compressive strength of concrete** using an **Artificial Neural Network (ANN)**.  
Concrete strength is a critical factor in civil engineering, and accurate prediction helps in improving construction quality and reducing experimental costs.

The model is trained on multiple concrete mixture components and optimized using deep learning techniques to achieve high predictive performance.

---

## 🧠 What is Artificial Neural Network (ANN)?

An **Artificial Neural Network (ANN)** is a machine learning model inspired by the human brain.  
It consists of:
- **Input Layer** – receives feature values
- **Hidden Layers** – learns complex non-linear relationships
- **Output Layer** – produces the final prediction  

ANNs are especially powerful when relationships between input and output are **non-linear**, as in real-world engineering problems.

---

## 📊 Dataset Description

The dataset contains different ingredients used in concrete preparation:

| Feature | Description |
|-------|------------|
| Cement | Cement content (kg/m³) |
| Blast Furnace Slag | Slag content (kg/m³) |
| Fly Ash | Fly ash content (kg/m³) |
| Water | Water content (kg/m³) |
| Superplasticizer | Chemical admixture (kg/m³) |
| Coarse Aggregate | Coarse aggregate (kg/m³) |
| Fine Aggregate | Fine aggregate (kg/m³) |
| Age | Age of concrete (days) |
| **CompressiveStrength** | Target variable (MPa) |

✔ No missing values  
✔ Duplicate records removed  
✔ Proper feature scaling applied  

---

## ⚙️ Project Workflow

1. **Data Loading & Exploration**
   - Checked shape, data types, duplicates, and null values

2. **Data Preprocessing**
   - Removed duplicate rows
   - Split data into training and testing sets
   - Applied **StandardScaler** for feature scaling

3. **Model Building (ANN)**
   - Used **Keras Sequential API**
   - Dense layers with ReLU activation
   - Batch Normalization & Dropout to prevent overfitting

4. **Model Training**
   - Optimized using **Adam optimizer**
   - Loss function: Mean Squared Error (MSE)

5. **Model Evaluation**
   - Evaluated using **R² Score**
   - Training & validation loss visualized

---

## 📐 Model Architecture

- Input Layer → Scaled numerical features  
- Hidden Layers → Dense + Batch Normalization + Dropout  
- Output Layer → Single neuron (Regression output)

---

## 📈 Evaluation Metric

- **R² Score (Coefficient of Determination)**  
  Measures how well the predicted values fit the actual values.  
  - R² = 1 → Perfect prediction  
  - R² = 0 → No predictive power  

---

## 🧪 Technologies Used

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  
- TensorFlow / Keras  

---

## 📁 Project Structure

Concrete-ANN-Project/
├── Data/
│ └── concrete.csv
├── Concrete.ANN.ipynb
├── README.md

---

## 👩‍💻 Author

**Inderpreet Kaur**  
Aspiring Data Scientist | Machine Learning Enthusiast  

📧 Email: *add-your-email-here*  
🔗 LinkedIn: *add-your-linkedin-profile-link*  

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Try advanced optimizers
- Compare ANN with traditional regression models
- Deploy model using Flask or Streamlit

---

⭐ If you like this project, don’t forget to give it a star!
