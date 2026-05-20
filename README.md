# Plant-Disease-Detection-System-Using-Deep-Learning
Intelligent-based Plant Disease Detection Web App using Flask and EfficientNetB4

# 🌿 Intelligent Plant Disease Detection System  


An AI-powered web application that detects plant leaf diseases using a deep learning model (**EfficientNetB4**) and provides detailed disease information including name, confidence score, cause, and cure. The system is built using Flask and trained on the PlantVillage dataset.

---

## 🚀 Project Overview

This project is an intelligent plant disease detection system where users can upload an image of a plant leaf through a web interface. The system processes the image using a trained deep learning model and predicts the disease type along with confidence score. It also provides detailed disease information such as cause and cure, and allows users to download a PDF report of the prediction.

---

## ✨ Key Features

- 📷 Upload plant leaf image through Flask web interface  
- 🧠 Deep Learning model (EfficientNetB4) for disease classification  
- 📊 Displays prediction result with confidence score (%)  
- 🌱 Shows disease cause and recommended cure  
- 🖼️ Displays uploaded image along with result  
- 📄 Downloadable PDF report of prediction result  
- ⚡ Fast and responsive web interface  
- 🎨 User-friendly UI designed using Bootstrap  

---

## ⚙️ How the System Works

1. User opens the web application  
2. Uploads a plant leaf image  
3. Flask backend receives the image  
4. Image is preprocessed and passed to the trained model  
5. Model predicts disease class  
6. System fetches disease details from JSON file  
7. Result is displayed on screen:
   - Uploaded image  
   - Disease name  
   - Confidence score  
   - Cause of disease  
   - Cure / treatment  
8. User can download a PDF report of the result  

---

## 🧠 Tech Stack

**Frontend:**
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

**Backend:**
- Flask (Python)

**AI Model:**
- TensorFlow / Keras
- EfficientNetB4
- NumPy

**Data Handling:**
- JSON (for disease cause & cure mapping)

---

## 📂 Project Structure
Plant-Disease-Detection/
│
├── app.py
├── plant_disease.json
├── model/
│ └── plant_disease_detection_model.keras
│
├── templates/
│ └── home.html
│
├── static/
│ ├── css/
│ ├── js/
│ └── images/
│
├── uploadimages/
│ └── (uploaded images stored here)
│
└── README.md

---

## 🧠 Model Information

- Model: EfficientNetB4  
- Input Size: 160 × 160 images  
- Output Classes: 38 plant disease categories  
- Dataset: PlantVillage Dataset  
- Activation Function: Softmax  
- Accuracy: ~95%  
Trained Model:
The trained deep learning model and related project files can be accessed from the link below:

🔗 Google Drive Link:  
https://drive.google.com/file/d/1Xg86ooNRNH96sT_U9PGI5F7iUzsWLjSJ/view?usp=drive_link


## 📊 Output Features

After image upload, the system displays:

- 🖼️ Uploaded Image  
- 🧾 Disease Name  
- 📊 Confidence Score (%)  
- 🦠 Disease Cause  
- 💊 Recommended Cure  
- 📄 Download PDF Report Button  

---

## 📄 PDF Report Feature

- Generates a report of prediction result  
- Includes uploaded image and disease details  
- Can be downloaded directly from web interface  
- Useful for documentation and agricultural reference  

---

## 👩‍💻 Developer

**Mahnoor Fatima**  
Final Year Project (FYP)  
Intelligent Plant Disease Detection System  using Deep Learning

---

## 📌 Future Improvements

- 📱 Mobile Application (Android/iOS)  
- 📡 Real-time camera detection  
- ☁️ Cloud deployment (AWS / Render / Azure)  
- 🌍 Multi-language support  
- 🔍 Multi-disease detection in single image  

---

## 📜 License

This project is developed for educational purposes as a Final Year Project (FYP).
