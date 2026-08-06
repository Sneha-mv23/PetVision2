# PetVision2
# 🐶 PetVision - AI Powered Dog Breed Identification

PetVision is an AI-powered web application that identifies dog breeds from images using Deep Learning. The application uses a fine-tuned ResNet50 model trained on the Stanford Dogs Dataset to classify images into one of 120 dog breeds. It also provides AI-generated care recommendations for the detected breed.

---

## 📌 Features

- 🐕 Detects 120 dog breeds from uploaded images
- 🧠 Fine-tuned ResNet50 deep learning model
- 📷 Upload image and get instant prediction
- 📊 Displays prediction 
- 🤖 AI-powered dog care recommendations
- 🌐 Interactive Streamlit web interface
- ⚡ Fast and user-friendly

---

## 🛠 Tech Stack

- Python
- PyTorch
- Torchvision
- Streamlit
- PIL (Pillow)
- NumPy
- Google Gemini API (AI Care Guide)
- Stanford Dogs Dataset

---

## 📂 Dataset

- **Dataset:** Stanford Dogs Dataset
- **Total Classes:** 120 Dog Breeds
- **Total Images:** 20,580

Dataset Structure:

```
Images/
Annotations/
```

---

## 🧠 Model

- Architecture: ResNet50
- Transfer Learning
- Data Augmentation
- CrossEntropy Loss
- Adam Optimizer

---

## 📁 Project Structure

```
PetVision/
│
├── app.py
├── best_model_scripted.pt
├── idx_to_class.json
├── requirements.txt
├── README.md
├── .gitignore 
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/PetVision.git
cd PetVision
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

## 📸 How to Use

1. Open the Streamlit application.
2. Upload a dog image.
3. Click **Predict**.
4. View the predicted breed and confidence score.
5. Read the AI-generated care recommendations.

---

## 📊 Model Performance

| Metric | Value |
|---------|--------|
| Classes | 120 |
| Dataset | Stanford Dogs |
| Model | ResNet50 |
| Test Accuracy | 83% |

---

## 🔮 Future Improvements

- Cat breed identification
- Multi-pet support
- Disease detection
- Vaccination reminders
- Mobile application
- Cloud deployment

---

## 👩‍💻 Author

**Sneha M V**

Master of Computer Applications (CUSAT)

---

## 📜 License

This project is intended for educational and research purposes.
