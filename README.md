# 🩺 Vaani — Voice AI Health Navigator for Rural India

## 🚀 Overview

**Vaani** is a voice-first AI-powered health assistant designed to bridge the **last-mile communication gap in rural healthcare**.

In rural India, the problem is not just lack of doctors—it is the **inability of patients to communicate symptoms clearly, understand diagnoses, and follow treatments correctly**.

Vaani empowers **ASHA workers (community health workers)** with voice AI to:

* capture patient symptoms in local dialects
* convert them into structured medical summaries
* simplify doctor instructions
* ensure treatment adherence through follow-ups

---

## 🎯 Problem Statement

Rural healthcare systems suffer from:

* ❌ Poor symptom articulation by patients
* ❌ Language and literacy barriers
* ❌ Unstructured data collection by ASHA workers
* ❌ Low treatment adherence (missed meds, no follow-ups)

👉 Result: Preventable conditions escalate into serious health issues.

---

## 💡 Solution

Vaani acts as a **voice-based AI health navigator** that:

1. 🎤 Converts patient conversations into structured medical data
2. 🧠 Generates concise summaries for doctors
3. 🔊 Translates prescriptions into simple voice instructions
4. 📞 Ensures follow-up through automated reminders

---

## 👥 Target Users

### Primary:

* **ASHA Workers** (frontline healthcare providers)

### Secondary:

* Rural Patients (low literacy, regional dialect speakers)
* Doctors (receive structured summaries)

---

## 🏗️ System Architecture (High-Level)

```
ASHA (Flutter App)
        │
        ▼
Voice Input (Audio)
        │
        ▼
Speech-to-Text (Google STT)
        │
        ▼
AI Processing (Gemini API)
        │
        ├── Structured Symptoms
        ├── Doctor Summary
        └── Patient Instructions
        │
        ▼
Firebase Backend (Firestore + Functions)
        │
        ▼
Follow-up System (Reminders / Calls)
        │
        ▼
Text-to-Speech (Google TTS)
        │
        ▼
Patient Voice Output
```

---

## ⚙️ Tech Stack

### 📱 Frontend

* Flutter (cross-platform mobile app)

### 🧠 AI / NLP

* Gemini API (Google AI)
* Prompt-based symptom extraction & summarization

### 🎤 Voice Processing

* Google Speech-to-Text (STT)
* Google Text-to-Speech (TTS)

### ☁️ Backend

* Firebase:

  * Firestore (database)
  * Authentication
  * Cloud Functions

### 📞 Follow-up System

* Firebase Scheduler / Cloud Functions
* Optional: Twilio / Exotel for voice calls

---

## 🔥 Core Features

* 🎤 **Voice-Based Symptom Capture**
* 🧠 **AI Symptom Structuring**
* 👨‍⚕️ **Doctor-Friendly Summary Generation**
* 🔊 **Prescription Simplification (Voice Output)**
* 📞 **Automated Follow-Up System**
* 🧭 **ASHA Assistance Mode (Guided Data Collection)**

---

## 📂 Project Structure

```
vaani/
│
├── frontend/       # Flutter app
├── backend/        # Firebase functions
├── ai/             # AI prompts & pipelines
├── docs/           # Documentation
├── assets/         # Shared assets
```

---

## 🧪 Getting Started

### 1. Clone the Repository

```
git clone https://github.com/sarveshghodke-7/gdsc-eternalx.git
cd vaani
```

---

### 2. Setup Frontend (Flutter)

```
cd frontend
flutter pub get
flutter run
```

---

### 3. Setup Backend (Firebase)

```
cd backend/functions
npm install
firebase deploy
```

---

### 4. Environment Variables

Create a `.env` file:

```
GEMINI_API_KEY=your_api_key
FIREBASE_PROJECT_ID=your_project_id
```

---

## ⚠️ Important Design Principles

* 🚫 Not a diagnostic tool (no medical advice generation)
* ✅ Focus on communication, structuring, and adherence
* 📶 Offline-first support for rural connectivity
* 🗣️ Voice-first UI (minimal typing)

---

## 📈 Impact

Vaani aims to:

* improve accuracy of rural consultations
* reduce doctor workload
* increase treatment adherence
* empower ASHA workers with AI tools

---

## 🧠 Future Scope

* Integration with national health systems
* Dialect-specific speech models
* Patient health history tracking
* AI-assisted risk detection

---

## 🤝 Contributors

* Frontend (Flutter)
* Backend (Firebase)
* AI/ML (NLP, Gemini)
* Product & UX

---

## 📜 License

This project is for academic / prototype purposes. Licensing to be defined for production use.

---

## 💬 Final Note

Vaani is not just an app.
It is an attempt to fix one of the most overlooked problems in healthcare:

> **Communication.**

---
