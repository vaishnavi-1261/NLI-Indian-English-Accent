# 🎤 Native Language Identification of Indian English Speakers Using HuBERT

### 👩‍💻 Project by: Vaishnavi V  
**Roll No:** 23WH1A1261  
**College:** BVRIT Hyderabad College of Engineering for Women  

---

## 📌 Project Overview

This project focuses on identifying the **native language (L1)** of Indian English speakers based on their **accent characteristics** using speech processing and deep learning techniques.

The system is trained to classify Indian accents like **Hindi, Telugu, Tamil, Kannada, Malayalam, etc.** from short English audio samples.

---

## 🎯 Objectives

✔ Build a speech-based **Native Language Identification (NLI)** model  
✔ Compare feature types: **MFCC vs HuBERT embeddings**  
✔ Analyze HuBERT **layer-wise performance**  
✔ Build a **Real-World Demo Application** – Accent-Aware Cuisine Recommendation  
✔ Study **generalization** across different speakers and contexts

---

## 📂 Dataset Used

**IndicAccentDB – Indian English Accent Dataset**  
Source: HuggingFace  
Includes audio from multiple Indian regional speakers speaking English words/sentences.

---

## 🧠 System Features

| Feature | Status |
|--------|:------:|
| MFCC-Based Accent Detection | ✔ |
| HuBERT Feature Extraction | ✔ |
| Layer-Wise Analysis | ✔ |
| Accent Prediction Web App | ✔ |
| GPU-based Model Training | ✔ |
| Word/Sentence Level Study | Future Scope |
| Age-Based Generalization | Future Scope |

---

## 🏗️ Model Architecture

### 1️⃣ MFCC-CNN Classifier
- Input: 40-Dim MFCC features
- CNN layers + Fully connected classifier
- Achieved **100% test accuracy**

### 2️⃣ HuBERT Representation Classifier
- Extract embeddings from 13 layers
- Logistic Regression for layer comparison
- Best performance: **Layer 5 – 86% Accuracy**

---

## 📊 Experimental Results

| Experiment | Accuracy | Macro-F1 |
|-----------|:-------:|:-------:|
| MFCC-CNN (Adult Speakers) | **1.000** | **1.000** |
| HuBERT Layer 5 | 0.860 | 0.819 |

✔ Confusion Matrix and Graphs included in `/reports`

---

## 🌍 Accent-Aware Cuisine Recommendation Demo

A Streamlit application that:

🎧 Takes an English audio sample  
🎯 Predicts the speaker’s accent  
🍽 Suggests regional food like:
- Malayalam accent → Appam, Puttu, Avial
- Punjabi accent → Amritsari Kulcha, Butter Chicken
- Telugu accent → Hyderabadi Biryani

> Enhances real-world personalization in restaurants 🔥
>
> 
## 📦 Project Files (Google Drive Submission Link)

All project files including models, reports, and final ZIP are stored in Google Drive:

🔗 **Google Drive URL:**  
https://drive.google.com/drive/folders/1oyTvnw6U14p9qYKFIeWN9YCFA6YRcGN_?usp=drive_link
---

## 🚀 How to Run the Demo (Colab)

```bash
!pip install streamlit
streamlit run app.py



