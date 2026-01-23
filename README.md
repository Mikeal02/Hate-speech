# 🛡️ Hate Speech Detection System

 Real-Time NLP Classification • ML-Powered • Production-Ready

A modern, end-to-end machine learning web application that detects hate speech in user-provided text with high accuracy.
Built with a clean Flask API, an interactive frontend, and a trained NLP classification model — designed for real-world content moderation scenarios. 
---

### 🌐 Live Demo: https://hate-speech-detectionv2.onrender.com
![Landing Page](LandingPage.png)
<!-- 🎥 GIF PLACEHOLDER Add a short demo GIF here showing text input → prediction result Recommended size: 800×400 -->
---

## ✨ Why This Project Exists

Hate speech moderation is one of the most practical and challenging problems in natural language processing.
Language is messy, emotional, and ambiguous — which makes automated detection both difficult and fascinating.

This project demonstrates how to:

- Train and evaluate an NLP classification model

- Serve ML predictions through a production-style backend

- Connect a real-time web interface to an ML system

- Deploy the entire pipeline for public access

It’s not just a model — it’s a complete ML product.

## ⚙️ Core Features

- 🔍 Real-time text classification

- 🤖 Machine learning–based hate speech detection

- 🌐 Interactive web interface

- 🧠 ~94% test accuracy on the evaluation dataset

- 🚀 Deployment-ready architecture

<!-- 🖼️ IMAGE PLACEHOLDER Add a UI screenshot highlighting prediction results -->

---

## 🧠 System Architecture (High Level)

- User submits text from the web interface

- Flask backend receives and processes the request

- Trained ML model analyzes linguistic patterns

- Prediction (Hate / Not Hate) is returned instantly

This clean separation between frontend, backend, and model makes the system easy to extend and scale.
---

## 🧰 Tech Stack
|Layer |	Technology|
|------|-----------|
|Backend API	|Flask |
| ML / NLP|	Python|
|Model Training|Jupyter Notebook|
|Frontend	|HTML, CSS, JavaScript|
|Utilities|	Custom preprocessing & helpers|
|Deployment|	Render (cloud-hosted)|

---

## 📁 Project Structure
```sh
### 📦 Hate-speech
├── app.py                 # Flask application entry point
├── hatespeech.ipynb       # Model training & experimentation
├── models/                # Saved ML model files
├── static/                # CSS / JavaScript assets
├── templates/             # HTML templates
├── utils.py               # Text preprocessing & helpers
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```
---

## 🚀 Getting Started Locally
1.Clone the repository
```sh
git clone https://github.com/Mikeal02/Hate-speech.git
cd Hate-speech
```
2.Create a virtual environment
```sh
python3 -m venv venv
source venv/bin/activate
```

3.Install dependencies
```sh
pip install -r requirements.txt
```

4.Run the application
```sh
python app.py
```

5.Open in browser
```sh
http://localhost:5000
```

## 🧪 How to Use

- Enter any text into the input field

- Submit the text

- Instantly receive a classification result

- This setup is ideal for:

  - NLP learning demos

  - Content moderation prototypes

  - ML portfolio showcases

---


## 📈 Model Performance

- Achieves approximately 94% accuracy on test data

- Evaluated on labeled hate speech datasets

- Designed as a baseline that can be upgraded to transformer models

Note: Hate speech classification is inherently subjective — accuracy reflects dataset alignment, not moral certainty.

🔮 Future Enhancements

🔐 User authentication & request tracking

🌍 Multi-language hate speech detection

🧠 Transformer-based models (BERT / RoBERTa)

📊 Batch prediction API endpoints

🎙️ Audio → text → moderation pipeline

## 📜 License

Licensed under the Apache 2.0 License.
Free to use, modify, and extend — attribution appreciated.
