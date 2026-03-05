# 🌿 Plant Disease Recognition System

A **Deep Learning based web application** that detects plant diseases from leaf images using **TensorFlow CNN models** and **Streamlit**.

This system helps farmers and researchers identify plant diseases quickly and accurately by uploading an image of a plant leaf.

---

## 🚀 Features

* Upload plant leaf images
* Deep learning disease prediction
* Supports **38 plant disease classes**
* Simple **Streamlit web interface**
* Fast and accurate prediction
* Interactive dashboard

---

## 🧠 Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Streamlit
* CNN (Convolutional Neural Network)

---

## 📂 Project Structure

```
Deep_learning_project
│
├── main.py
├── trained_model.keras
├── requirements.txt
├── HomePage.jpeg
├── Train_plant_disease.ipynb
├── Test_Plant_Disease.ipynb
├── training_model.ipynb
├── .gitignore
│
└── Plant_Diseases_Datasets/
    ├── train
    ├── valid
    └── test
```

---

## 📊 Dataset

The dataset consists of **87,000+ RGB images of plant leaves** categorized into **38 classes of plant diseases and healthy leaves**.

Dataset Split:

* **Training Images:** 70,295
* **Validation Images:** 17,572
* **Test Images:** 33

The dataset was augmented offline to improve model performance.

---

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/yourusername/Plant-Disease-Recognition.git
```

Move to project folder:

```
cd Plant-Disease-Recognition
```

Install required libraries:

```
pip install -r requirements.txt
```

---

## ▶️ Run the Application

Start the Streamlit web app:

```
streamlit run main.py
```

The app will open in your browser:

```
http://localhost:8501
```

---

## 🖥️ Application Pages

### Home

Displays project introduction and instructions.

### About

Shows dataset information and project details.

### Disease Recognition

Upload a plant leaf image and the model will predict the disease.

---

## 🔍 Model Details

* Model Type: **Convolutional Neural Network (CNN)**
* Framework: **TensorFlow / Keras**
* Input Size: **128 × 128 RGB images**
* Output Classes: **38 plant diseases**

---

## 📸 How to Use

1. Open the Streamlit application
2. Navigate to **Disease Recognition**
3. Upload a plant leaf image
4. Click **Predict**
5. View the predicted disease

---

## 🌱 Example Prediction

```
Tomato___Early_blight
Apple___Black_rot
Potato___Late_blight
```

---

## 📌 Future Improvements

* Mobile friendly interface
* Real-time camera detection
* More plant species support
* Deployment on cloud

---

