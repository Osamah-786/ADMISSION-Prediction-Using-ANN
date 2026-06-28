# 🎓 Admission Prediction using Artificial Neural Networks (ANN)

A Machine Learning project that predicts the probability of a student's admission to a university using an Artificial Neural Network (ANN) built with TensorFlow and Keras.

---

## 📌 Project Overview

This project uses an Artificial Neural Network (ANN) to estimate a student's **Chance of Admit** based on academic and profile-related features such as:

- GRE Score
- TOEFL Score
- University Rating
- Statement of Purpose (SOP)
- Letter of Recommendation (LOR)
- CGPA
- Research Experience

The model is trained using TensorFlow/Keras and evaluated using the **R² Score**, making it a regression problem.

---

## 📂 Project Structure

```
Admission-Prediction-ANN/
│
├── Admission-Predict-ANN.ipynb     # Jupyter Notebook
├── Admission_Predict.xls           # Dataset
├── README.md
```

---

## 📊 Dataset Features

| Feature | Description |
|----------|-------------|
| GRE Score | Graduate Record Examination Score |
| TOEFL Score | TOEFL Examination Score |
| University Rating | Rating of University (1-5) |
| SOP | Statement of Purpose Strength |
| LOR | Letter of Recommendation Strength |
| CGPA | Undergraduate CGPA |
| Research | Research Experience (0 = No, 1 = Yes) |
| Chance of Admit | Target Variable |

---

## 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

---

## ⚙️ Machine Learning Workflow

### 1. Data Loading
- Load dataset using Pandas
- Explore dataset

### 2. Data Cleaning
- Remove unnecessary columns
- Check missing values
- Check duplicate records

### 3. Data Preprocessing
- Split features and target
- Train-Test Split
- Feature Scaling using MinMaxScaler

### 4. Model Building

Neural Network Architecture:

```
Input Layer (7 Features)
        ↓
Dense Layer (7 neurons, ReLU)
        ↓
Dense Layer (7 neurons, ReLU)
        ↓
Output Layer (1 neuron, Linear)
```

---

## 🧠 Model Configuration

| Parameter | Value |
|-----------|-------|
| Hidden Layers | 2 |
| Neurons | 7, 7 |
| Activation | ReLU |
| Output Activation | Linear |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Epochs | 100 |

---

## 📈 Model Evaluation

The model performance is evaluated using:

- **R² Score**
- Training Loss
- Validation Loss

A loss curve is plotted to visualize the training process.

---

## 📉 Training Visualization

The notebook plots:

- Training Loss
- Validation Loss

This helps monitor overfitting and convergence.

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/Admission-Prediction-ANN.git
```

### Move into Project

```bash
cd Admission-Prediction-ANN
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```
Admission-Predict-ANN.ipynb
```

---

## 📦 Required Libraries

```python
numpy
pandas
matplotlib
scikit-learn
tensorflow
keras
```

---

## 🎯 Learning Outcomes

Through this project, I learned:

- Data preprocessing
- Feature scaling
- Train-Test splitting
- Building ANN models
- Regression using Neural Networks
- TensorFlow & Keras
- Model evaluation using R² Score
- Training history visualization

---

## 📌 Future Improvements

- Hyperparameter tuning
- Dropout layers
- Batch Normalization
- Early Stopping
- Model Saving
- Deploy using Streamlit or Flask
- Compare with Linear Regression, Random Forest, and XGBoost

---

## 👨‍💻 Author

**Shaikh Osamah**

- AI & Machine Learning Enthusiast
- B.Tech CSE (AI & ML)
- Passionate about Deep Learning, Generative AI, and Full-Stack AI Applications

---

## ⭐ If you found this project useful, don't forget to star the repository!
