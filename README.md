<div align="center">

# 🧠 AI Mental Health Companion

### Multimodal Pre-Screening Triage System

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Google Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*A multimodal AI system for pre-screening ADHD, depression, autism, and social anxiety using parallel text, voice, and facial-expression models with weighted probability aggregation.*

[Features](#features) · [Architecture](#architecture) · [Models](#models) · [Installation](#installation) · [API Docs](#api-documentation)

</div>

---

## 📋 Overview

This project implements a **multimodal mental health pre-screening system** that combines four independent classification pathways — text, voice, facial expression, and questionnaire — to generate weighted probability scores for mental health conditions. The system is designed as a **triage tool**, not a diagnostic replacement.

## ✨ Features

- 🔤 **Text Analysis** — CatBoost NLP model for sentiment and mental health indicator detection
- 🎤 **Voice Analysis** — MFCC/CNN pipeline for emotional state classification from voice patterns
- 😀 **Facial Expression** — MediaPipe + Random Forest pipeline for real-time facial affect analysis
- 📝 **Adaptive Questionnaire** — 14-question triage questionnaire with branching logic
- 🤖 **Gemini Integration** — Gemini 2.0 Flash as the conversational interface layer
- 📊 **Multimodal Fusion** — Weighted probability aggregation across all modalities
- 📱 **Mobile App** — Flutter frontend for accessible user interaction
- ⚡ **FastAPI Backend** — High-performance API with WebSocket support

## 🏗️ Architecture

```mermaid
graph LR
    A[📱 Flutter App] --> B[⚡ FastAPI Backend]
    
    B --> C[🔤 Text Classifier<br/>CatBoost NLP]
    B --> D[🎤 Voice Analyzer<br/>MFCC + CNN]
    B --> E[😀 Facial Pipeline<br/>MediaPipe + RF]
    B --> F[📝 Questionnaire<br/>Adaptive 14-Q]
    
    C --> G[🧮 Weighted Probability<br/>Aggregator]
    D --> G
    E --> G
    F --> G
    
    G --> H[📊 Triage Report]
    
    B --> I[🤖 Gemini 2.0 Flash<br/>Conversational Layer]
    I --> A
```

## 🧠 Models

| Model | Input | Architecture | Output |
|-------|-------|-------------|--------|
| **Text Classifier** | User text responses | CatBoost + TF-IDF | Condition probabilities |
| **Voice Analyzer** | Audio recordings | MFCC → CNN | Emotional state scores |
| **Facial Pipeline** | Camera feed | MediaPipe → Random Forest | Expression classification |
| **Questionnaire** | User answers | Rule-based scoring | Risk assessment scores |

## 🗂️ Project Structure

```
AI-Mental-Health-Companion/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── models/
│   │   │   ├── text_classifier.py      # CatBoost NLP model
│   │   │   ├── voice_analyzer.py       # MFCC/CNN voice analysis
│   │   │   ├── facial_pipeline.py      # MediaPipe facial recognition
│   │   │   ├── questionnaire.py        # Adaptive questionnaire
│   │   │   └── aggregator.py           # Weighted probability fusion
│   │   ├── services/
│   │   │   ├── gemini_service.py       # Gemini API integration
│   │   │   └── report_generator.py     # Triage report generation
│   │   └── config.py
│   ├── trained_models/                 # Saved model weights
│   ├── requirements.txt
│   └── Dockerfile
├── mobile/
│   └── flutter_app/
├── data/
│   ├── text_dataset/
│   ├── audio_samples/
│   └── facial_data/
├── notebooks/
│   ├── text_model_training.ipynb
│   ├── voice_model_training.ipynb
│   └── facial_model_training.ipynb
├── docs/
├── LICENSE
└── README.md
```

## 🚀 Installation

```bash
git clone https://github.com/mahmodelmalah/AI-Mental-Health-Companion.git
cd AI-Mental-Health-Companion/backend

python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# Set environment variables
export GEMINI_API_KEY="your-api-key"

# Run the server
uvicorn app.main:app --reload --port 8000
```

## ⚠️ Disclaimer

This system is a **pre-screening triage tool** and is **NOT** a replacement for professional mental health diagnosis. Always consult qualified healthcare professionals for mental health concerns.

## 📬 Contact

**Mahmoud Elmalah** — [mahmodcool5@gmail.com](mailto:mahmodcool5@gmail.com)

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
