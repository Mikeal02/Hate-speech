# Hate Speech Detector

A **lightweight web application** that classifies text input as hate speech or not using a trained machine learning model.  
This app features a clean **frontend interface**, a **Flask backend API**, and delivers **real-time predictions** directly in the browser — making it practical for content moderation and NLP demos.

Live Demo: 🧪 https://hate-speech-detectionv2.onrender.com

---

## 🚀 Project Summary

Hate speech detection is a classic natural language processing (NLP) task where the goal is to identify abusive or harmful language in user-generated text. This project combines a trained classification model with a web app that allows users to input text and receive instant predictions.

The system demonstrates:
- **Python backend (Flask)** for model serving  
- **Machine learning classification** for hate speech detection  
- **Web frontend** for user interaction  
- **Deployment-ready structure** for real usage

This is a great portfolio piece for anyone aiming for roles in backend engineering, AI/ML, or full-stack design.

---

## 🛠 Tech Stack

| Component | Technology |
|-----------|------------|
| Backend API | Flask |
| ML Model | Python |  
| Notebook | Jupyter (`hatespeech.ipynb`) |
| Utilities | `utils.py` |
| Dependencies | See `requirements.txt` |
| Deployment | Render / Heroku / similar |

---

## 🧠 How It Works

1. **User inputs text** via the frontend.
2. **Flask API receives the request** and forwards the text to the model.
3. **Model predicts** whether the text contains hate speech.
4. **Prediction is returned** and shown instantly in the browser.

Since hate speech detection involves ambiguous human language, the model was evaluated and achieves approx **94% test accuracy** on the chosen dataset.

---

## 📦 Installation

1. Clone the repository  
   ```bash
   git clone https://github.com/Mikeal02/Hate-speech.git
   cd Hate-speech
   
2. Create and activate a virtual environment
```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies
```bash
pip install -r requirements.txt
```

4. Run the Flask app
```bash
python app.py
```

5. Open your browser and go to: http://localhost:5000

🧪 Usage Example

Once the app is running in your browser:

Enter any text in the input field.

Click Submit.

The app will display whether the text contains Hate Speech or Not Hate Speech.

This is ideal for content moderation demos or learning how NLP models integrate with web apps.
```bash
📁 Project Structure
📦 Hate-speech
├── app.py                  # Flask app entry point
├── hatespeech.ipynb        # Model training / exploration notebook
├── models/                 # Saved ML models
├── static/                 # Frontend static files (CSS / JS)
├── templates/              # HTML templates (Flask)
├── utils.py                # Utility functions
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

💡 Future Improvements

Add user authentication + usage tracking

Support multi-language hate speech detection

Improve model with transformer-based NLP (BERT / RoBERTa)

Add API endpoints for batch predictions

Real-time audio speech detection + moderation

📜 License

This project is licensed under the Apache-2.0 License.
Feel free to use or extend it in your applications.
