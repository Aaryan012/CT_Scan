# CT Scan Lung Cancer Detection using OpenCV & Streamlit

This project is a **CT Scan Image Classification System** that predicts **four types of chest cancers** using machine learning and computer vision techniques.  
It reads CT scan images, processes them using **OpenCV**, and classifies them into one of four categories with the help of a trained Support Vector (SV) algorithm.

---

##  Project Overview

Lung cancer is one of the leading causes of cancer-related deaths worldwide.  
Early detection through imaging can help save lives.  
This project automates the detection process by analyzing CT scan images and predicting the type of cancer using machine learning.

The system is built using:
- **OpenCV** – for image processing  
- **NumPy & Pandas** – for data handling and preprocessing  
- **Matplotlib & Seaborn** – for visualization  
- **Support Vector (SV) Algorithm** – for classification  
- **Streamlit** – for the interactive web-based user interface

---

## 🧠 Model Details

- The dataset consists of CT scan images of lungs categorized into:
  1. **Squamous Cell Carcinoma**
  2. **Large Cell Carcinoma**
  3. **Adenocarcinoma**
  4. **Normal**

- Multiple algorithms were tested (e.g., Random Forest, KNN, Logistic Regression),  
  but the **Support Vector (SV)** algorithm provided the **highest accuracy**.

---

## 🧩 Features

- 🖼️ Reads CT scan images uploaded by the user  
- 🤖 Predicts cancer type using a trained ML model  
- 📊 Displays prediction results clearly in the Streamlit web app  
- 📈 Includes data visualization of training performance and class distribution  

---

## 💻 Tech Stack

| Category | Technologies Used |
|-----------|-------------------|
| Programming | Python |
| Libraries | OpenCV, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn |
| Interface | Streamlit |
| Algorithm | Support Vector Classifier (SVC) |

---

## 🧪 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
